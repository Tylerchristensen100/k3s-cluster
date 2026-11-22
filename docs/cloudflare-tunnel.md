# Cloudflare Tunnel (public access)

Selected apps are published on the internet as `https://<app>.cluster.freethegnomes.org`, behind **Cloudflare Access** (Cloudflare's login page). No router ports are opened: `cloudflared` runs in the cluster and dials out to Cloudflare.

```text
browser ──► Cloudflare edge (TLS, Access login) ──► tunnel ◄── cloudflared pods (ns cloudflare-tunnel)
                                                                      │ https, original Host header
                                                                      ▼
                                                    Traefik ──► app Ingress <app>.cluster.freethegnomes.org
```

Two bundles, because Fleet ignores raw YAML next to a chart pulled from a Helm repo: `infrastructure/cloudflare-tunnel-config` (raw manifests) and `infrastructure/cloudflare-tunnel` (the chart, `dependsOn` the first).

| What | Where |
| --- | --- |
| cloudflared (Helm chart [`cloudflare/cloudflare-tunnel`](https://github.com/cloudflare/helm-charts/tree/main/charts/cloudflare-tunnel), 2 replicas) | [`infrastructure/cloudflare-tunnel/fleet.yaml`](../infrastructure/cloudflare-tunnel/fleet.yaml) |
| Tunnel credentials (`credentials.json`) | `infrastructure/cloudflare-tunnel-config/credentials.sealed.yaml` (SealedSecret `cloudflare-tunnel-credentials`) |
| NetworkPolicy: DNS, Traefik and the public internet only (no LAN, no app pods) | [`infrastructure/cloudflare-tunnel-config/networkpolicy.yaml`](../infrastructure/cloudflare-tunnel-config/networkpolicy.yaml) |
| Namespace | Created by Fleet from `defaultNamespace` (deliberately no `namespace.yaml`, so neither bundle owns it) |
| Access policy, DNS record, edge certificate | Cloudflare dashboard (not in Git) |

The tunnel has a single rule: `*.cluster.freethegnomes.org` goes to Traefik, everything else gets 404. **An app is public only if its Ingress lists `<app>.cluster.freethegnomes.org`**. Traefik returns 404 for any other name.

## What is published

| App | Public URL | Own login behind Access? |
| --- | --- | --- |
| Homepage | `https://homepage.cluster.freethegnomes.org` | No (Access is the only gate) |
| Uptime Kuma | `https://uptime-kuma.cluster.freethegnomes.org` | Yes |
| Beszel | `https://beszel.cluster.freethegnomes.org` | Yes |
| AdGuard Home | `https://adguard-home.cluster.freethegnomes.org` | Yes |
| Home Assistant | `https://home-assistant.cluster.freethegnomes.org` | Yes |

Deliberately **not** published:

- **Sealed Secrets web**: no auth of its own, LAN-only by design ([secrets.md](secrets.md)).
- **Speedtest Tracker**: `APP_URL`/`ASSET_URL` are pinned to the `.home` host, so assets would not load off-LAN. To publish it, change both to the public URL (then it breaks on the LAN name instead).
- **Messages Archiver**: its Ingress lives in the private repo's chart.
- **Rancher**: not managed here, and it is the cluster's admin console.

Homepage's tiles still link to the `.home` URLs, which only resolve on the LAN.

## One-time setup

Run all of this **on the PC** (PowerShell) unless noted.

1. **Edge certificate (do this first).** Cloudflare's free Universal SSL covers `freethegnomes.org` and `*.freethegnomes.org`, but **not** a second level such as `*.cluster.freethegnomes.org`. Without a certificate for it, browsers fail the TLS handshake at Cloudflare. In the dashboard, go to SSL/TLS -> Edge Certificates and order an Advanced Certificate for `*.cluster.freethegnomes.org` (needs Advanced Certificate Manager, a paid add-on). The free alternative is one-level names, which means changing every host in this setup.
2. **Access application (before DNS, so nothing is ever public without a login).** Zero Trust -> Access -> Applications -> Add -> Self-hosted. Domain: subdomain `*.cluster`, domain `freethegnomes.org`. Add an Allow policy, e.g. *Emails* = your address, with the One-time PIN or Google login method.
3. **Create the tunnel:**

   ```powershell
   winget install --id Cloudflare.cloudflared
   cloudflared tunnel login                 # browser: pick freethegnomes.org
   cloudflared tunnel create k3s-cluster    # writes C:\Users\<you>\.cloudflared\<TUNNEL-UUID>.json
   ```

   The name must match `tunnelName` in `fleet.yaml`. The JSON file is the tunnel's credential: anyone holding it can serve your hostnames.
4. **Seal the credentials** (namespace `cloudflare-tunnel`, name `cloudflare-tunnel-credentials`, key `credentials.json`):
   - Web UI: paste the full contents of the JSON file as the value of key `credentials.json`, then save the output as `infrastructure/cloudflare-tunnel-config/credentials.sealed.yaml`.
   - Or the CLI from Git Bash (needs `kubeseal`): `scripts/seal.sh cloudflare-tunnel cloudflare-tunnel-credentials infrastructure/cloudflare-tunnel-config/credentials.sealed.yaml credentials.json=@"$HOME/.cloudflared/<TUNNEL-UUID>.json"`

   Then `python scripts/lint.py`, commit and push. Keep the JSON out of the repo. Store it in a password manager and delete it from disk; you need it only to re-seal.
5. **DNS:** `cloudflared tunnel route dns k3s-cluster "*.cluster.freethegnomes.org"`. This creates a proxied CNAME `*.cluster` -> `<TUNNEL-UUID>.cfargotunnel.com`. You can also create it in the DNS dashboard.

## Verify

On the node:

```sh
kubectl -n cloudflare-tunnel get pods,sealedsecret,networkpolicy,resourcequota
kubectl -n cloudflare-tunnel logs deploy/cloudflare-tunnel | grep -i "registered tunnel connection"
```

On the PC: `cloudflared tunnel info k3s-cluster` lists the active connectors. Opening a public URL in a private window should show the Access login first, then the app.

If pods sit in `ContainerCreating` with `secret "cloudflare-tunnel-credentials" not found`, the `github-infrastructure-cloudflare-tunnel-config` bundle hasn't deployed or the SealedSecret didn't decrypt (`kubectl -n cloudflare-tunnel describe sealedsecret`).

## Publishing another app

Add the public name to the app's Ingress, in both `spec.tls[].hosts` and a second `spec.rules[]` entry (see `apps/uptime-kuma/ingress.yaml`). Nothing changes in the tunnel or in Cloudflare, because the wildcard DNS record and Access app already cover it. Check first that the app has its own login or is fine behind Access alone, and that it doesn't hard-code its URL (like Speedtest Tracker). Some apps check the Host header (Homepage needs `HOMEPAGE_ALLOWED_HOSTS`).

To unpublish, remove those two lines from the Ingress.

## Caveats

- **Access is the security boundary.** If the Access application is deleted or its policy loosened, every published app is open to the internet. Homepage has no login of its own.
- **Home Assistant mobile app:** the companion app can't complete the Access login flow reliably. Either keep using the LAN URL on the phone, or add an Access policy for the app (service token or bypass rule for specific paths), which weakens the gate.
- cloudflared -> Traefik uses `noTLSVerify`, because Traefik's certificate comes from the internal CA. This hop stays inside the cluster.
- Apps see Traefik/cloudflared as the client. The real client IP is in the `Cf-Connecting-Ip` / `X-Forwarded-For` headers (Home Assistant trusts `10.42.0.0/16` as proxies already).
- The chart only defines a liveness probe (`/ready` on port 2000) and no readiness probe. That's fine here, because nothing routes to the pods through a Service.
