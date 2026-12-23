# Keycloak on Tailscale

[keycloak.yaml](../../kubernetes/argo/manifests/keycloak.yaml) runs one Keycloak
replica. Upgrades briefly interrupt sign-in while Kubernetes replaces the pod.
Realms, users and clients live in the `keycloak` database on
[PostgreSQL cluster01](postgres.md), in the `data` schema.

## First sync

1. Create a 1Password Login named `keycloak-bootstrap` in the `homelab` vault.
   Set `username` and a generated `password` for the temporary administrator.
   The PostgreSQL operator and PushSecret supply the separate database login.
2. Once the manifests reach `main`, check `postgres.manifest` and
   `keycloak.manifest` in Argo CD. They sync independently. The Keycloak pod
   waits for External Secrets to retrieve both logins.
3. Check the rollout without printing credentials.

   ```sh
   kubectl -n postgres get pushsecret cluster01.keycloak.owner
   kubectl -n keycloak get externalsecret keycloak
   kubectl -n keycloak rollout status deployment/keycloak --timeout=5m
   kubectl -n keycloak get ingress keycloak-tailscale
   ```

4. From a tailnet device, check the issuer and open the
   [admin console](https://keycloak.rat-shilling.ts.net/admin/).
   The issuer should be `https://keycloak.rat-shilling.ts.net/realms/master`.

   ```sh
   curl -fsS https://keycloak.rat-shilling.ts.net/realms/master/.well-known/openid-configuration | jq -r .issuer
   ```

5. Create a permanent administrator with MFA and verify access in a separate
   browser session. Delete the [temporary account](https://www.keycloak.org/server/bootstrap-admin-recovery)
   in Keycloak. Remove the two bootstrap entries from the ExternalSecret and
   the corresponding environment variables from the Deployment in Git.
   Wait for a healthy sync before retiring the 1Password bootstrap item.

## Network access

The Tailscale proxy terminates HTTPS. Only the `keycloak-tailscale` proxy can
reach the application on TCP 8080 through the pod policy. The Service omits
the management port. Outbound traffic is limited to cluster DNS and PostgreSQL.
Add specific egress rules before enabling SMTP or an external identity provider.
