# OpenTodo on Tailscale

Once the [ApplicationSet](../../kubernetes/argo/manifests/argocd.yaml) and
[OpenTodo manifest](../../kubernetes/argo/manifests/opentodo.yaml) reach
`main`, Argo CD creates `opentodo.manifest`. Its child Application,
`opentodo`, installs the [upstream Helm chart](https://open-todo.app/docs/self-hosting/kubernetes/).

## First sign-in

1. Check that both Applications have synced, the setup Secret is ready and the
   Ingress has the expected address.

   ```sh
   kubectl -n argocd get applications opentodo.manifest opentodo
   kubectl -n opentodo get externalsecret opentodo-setup-token
   kubectl -n opentodo get pvc opentodo-data
   kubectl -n opentodo rollout status deployment/opentodo --timeout=5m
   kubectl -n opentodo get ingress opentodo-tailscale
   ```

2. From a device allowed by your tailnet policy, check the health endpoint.
   Expect a JSON response with `"status":"ok"`.

   ```sh
   curl -fsS https://opentodo.rat-shilling.ts.net/healthz
   ```

3. External Secrets generates the setup token in the cluster. On macOS, copy it
   without printing it to the terminal.

   ```sh
   kubectl -n opentodo get secret opentodo-setup-token -o jsonpath='{.data.password}' | base64 -d | pbcopy
   ```

4. Open [OpenTodo](https://opentodo.rat-shilling.ts.net) and paste the token
   when creating the owner account. The token is only used for initial setup.
   Further accounts require an invitation.

## Access and storage

The Tailscale proxy terminates HTTPS and forwards requests to the ClusterIP
Service on port 80. The pod policy allows TCP 8080 only from the
`opentodo-tailscale` proxy in the `tailscale` namespace. Funnel is disabled.
Outbound connections are limited to cluster DNS and TCP 443. Add a rule for
the specific mail server and port before enabling SMTP.

SQLite and attachments share the 10 GiB `opentodo-data` Hetzner Cloud volume.
Keep one replica. The chart stops the old pod before starting its replacement,
so expect a brief interruption during upgrades. Back up the data outside the
volume before changing the chart version.
