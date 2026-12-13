# k3s-cluster Architecture

GitOps repository for a single-node k3s homelab. Pushing to `main` deploys, using Rancher Fleet.

```
GitHub repo ──► Rancher Fleet (GitRepo) ──► k3s node
   infrastructure/: Traefik (HTTPS redirect), cert-manager (internal CA), Sealed Secrets, Cloudflare Tunnel
   apps/: Home Assistant, AdGuard Home, Uptime Kuma, Beszel, Homepage, Speedtest Tracker, ...
Internet ──► Cloudflare Tunnel (outbound only, Cloudflare Access login) ──► Traefik ──► app
```

- **Convention over config:** each app is one Fleet bundle with a namespace, deployment, service, ingress, PVC, NetworkPolicy and LimitRange/ResourceQuota. Bundle ordering uses `dependsOn`.
- **Security:** secrets are Sealed Secrets only, and only the public cert is committed. A Claude Code hook (`block-secrets.py`) blocks plaintext secrets. Every app has a NetworkPolicy, and no inbound ports are open because the tunnel is outbound-only.
- **Quality gates:** `scripts/lint.py` is a custom linter that enforces the conventions (pinned images, TLS ingress, doc links). CI also runs kubeconform schema validation and ShellCheck. Renovate keeps versions current.
- **Docs:** architecture, runbook, bootstrap, node setup, secrets and per-app guides.
- **Dev tooling:** shared Claude Code config with `/pre-push`, `/check-cluster` and `/new-app` commands.

**Skills shown:** Kubernetes, GitOps, zero-trust ingress, secrets management, policy-as-code, documentation discipline, AI-assisted workflow.
