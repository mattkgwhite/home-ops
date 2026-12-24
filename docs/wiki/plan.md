# Home Ops Wiki.js documentation and catalog

## Summary

Create a central reference for the services, apps, and websites you run, where they’re hosted, how they’re deployed, and how to operate them. Write the Markdown under `docs/wiki/` for the `/home-ops` section of your existing Wiki.js site.

The first draft will document systems supported by this repo and provide a reusable format for adding systems hosted or managed elsewhere. **Wait for explicit approval before writing the documentation.** The generated Markdown will go through manual review before publication.

## Content and navigation

| Sidebar entry | Wiki path | First-draft content |
|---|---|---|
| Home | `/home-ops` | Architecture overview, repository orientation, and section links |
| Catalog | `/home-ops/catalog` | Services, apps, and websites, with deployment methods, hosting locations, and links to runbooks |
| Platform | `/home-ops/platform` | Talos and Omni, Argo CD, Kubernetes networking, DNS, certificates, credential management, storage, PostgreSQL, monitoring, and controllers |
| Host & Automation | `/home-ops/host-automation` | Hetzner and Proxmox hosting, VM provisioning, Ansible, and Nix |
| Operations | `/home-ops/operations` | Deployments, rollbacks, troubleshooting, backup and restore, and known gaps |

Use `home.md` for `/home-ops`, one Markdown file per section index, and one file per topic or catalog entry. Record the sidebar order and targets on Home. Use standard Markdown links to the `/home-ops/...` page paths.

## Catalog and runbooks

- Record each entry’s name, type, purpose, deployment status and method, and hosting provider, platform, and environment where known. Include public URLs only with explicit approval. Mark unknown details as unverified.
- Seed the catalog with repo-backed apps and shared services. Write individual runbooks for Authelia, Excalidraw, Forgejo, Glance, Gotify, Homarr, n8n, OpenBao, RustFS, and Vikunja. Link shared infrastructure entries to their Platform pages.
- Include a reusable Markdown template for adding services, apps, and websites outside this repo, including VM, container, static hosting, and managed-platform deployments.
- Give each runbook dependencies, routine actions, verification steps, and common failure symptoms. Include rollback or recovery steps where supported by the sources. Label historical, experimental, and proposed material and flag gaps in backup or restore coverage.

## Acceptance checks

- Verify that each catalog entry and runbook is reachable from its index and that internal links resolve to the intended pages or headings.
- Cross-check deployment claims and operational steps against tracked sources. Validate safe command examples where possible and flag items that need live verification.
- Review all prose, code blocks, and links for secret values, credential identifiers and locations, and tailnet references. Exclude anything that reveals those details.
- Deliver the Markdown and a short list of items for manual review. Live deployment, sync, sidebar configuration, and publication are outside this pass.
