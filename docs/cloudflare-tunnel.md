# Cloudflare Tunnel (public access)

Rancher and selected apps are published on the internet behind **Cloudflare Access** (Cloudflare's login page): Rancher at `https://cluster.freethegnomes.org`, apps at `https://<app>-cluster.freethegnomes.org`. No router ports are opened: `cloudflared` runs in the cluster and dials out to Cloudflare.

```text
browser ──► Cloudflare edge (TLS, Access login) ──► tunnel ◄── cloudflared pods (ns cloudflare-tunnel)
                                                                      │ https, original Host header
                                                                      ▼
                                                    Traefik ──► Ingress with that public host
```

**Why `<app>-cluster` and not `<app>.cluster`:** Cloudflare's free Universal SSL certificate covers `freethegnomes.org` and `*.freethegnomes.org`, one level deep. A name such as `homepage.cluster.freethegnomes.org` has no certificate, and browsers fail with `ERR_SSL_VERSION_OR_CIPHER_MISMATCH`. Two-level names need Advanced Certificate Manager (paid). `scripts/lint.py` rejects them.

There are two bundles, because Fleet ignores raw YAML next to a chart pulled from a Helm repo: `infrastructure/cloudflare-tunnel-config` (raw manifests) and `infrastructure/cloudflare-tunnel` (the chart, `dependsOn` the first).

| What | Where |
| --- | --- |
| cloudflared (Helm chart [`cloudflare/cloudflare-tunnel`](https://github.com/cloudflare/helm-charts/tree/main/charts/cloudflare-tunnel), 2 replicas) and its per-host rules | [`infrastructure/cloudflare-tunnel/fleet.yaml`](../infrastructure/cloudflare-tunnel/fleet.yaml) |
| Tunnel credentials (`credentials.json`) | `infrastructure/cloudflare-tunnel-config/credentials.sealed.yaml` (SealedSecret `cloudflare-tunnel-credentials`) |
| NetworkPolicy: DNS, Traefik and the public internet only (no LAN, no app pods) | [`infrastructure/cloudflare-tunnel-config/networkpolicy.yaml`](../infrastructure/cloudflare-tunnel-config/networkpolicy.yaml) |
| Namespace | Created by Fleet from `defaultNamespace` (deliberately no `namespace.yaml`, so neither bundle owns it) |
| Rancher's public Ingress | [`infrastructure/rancher-public/ingress.yaml`](../infrastructure/rancher-public/ingress.yaml) (separate from Rancher's Helm-managed Ingress) |
| Access application, DNS records | Cloudflare dashboard (not in Git) |

A public name works only when all four of these exist; anything missing gives a 404 or no answer:

1. A rule in the tunnel's `ingress:` list (`fleet.yaml`). These rules send the request to Traefik.
2. The host in an Ingress (`spec.tls[].hosts` and `spec.rules[]`). `scripts/lint.py` checks that 1 and 2 match.
3. A proxied DNS record: CNAME `<name>` → `acc42ed8-a734-4358-b9d3-679f16b7fbc0.cfargotunnel.com`.
4. The hostname in the Access application. Add it **before** the DNS record.

## What is published

| App | Public URL | Own login behind Access? |
| --- | --- | --- |
| Rancher | `https://cluster.freethegnomes.org` | Yes (full cluster admin; keep Access strict) |
| Homepage | `https://homepage-cluster.freethegnomes.org` | No (Access is the only gate) |
| Uptime Kuma | `https://uptime-kuma-cluster.freethegnomes.org` | Yes |
| Beszel | `https://beszel-cluster.freethegnomes.org` | Yes |
| AdGuard Home | `https://adguard-home-cluster.freethegnomes.org` | Yes |
| Home Assistant | `https://home-assistant-cluster.freethegnomes.org` | Yes |

Deliberately **not** published:

- **Sealed Secrets web**: no auth of its own, LAN-only by design ([secrets.md](secrets.md)).
- **Speedtest Tracker**: `APP_URL`/`ASSET_URL` are pinned to the `.home` host, so assets would not load off-LAN. To publish it, change both to the public URL (then it breaks on the LAN name instead).
- **Messages Archiver**: its Ingress lives in the private repo's chart.

Homepage's tiles still link to the `.home` URLs, which only resolve on the LAN.

## One-time setup

Run all of this **on the PC** (PowerShell) unless noted. The cloudflared CLI is at `C:\Program Files (x86)\cloudflared\cloudflared.exe` (installed with `winget install --id Cloudflare.cloudflared`).

1. **Access application (before DNS, so nothing is ever public without a login).** Zero Trust → Access → Applications → Add → Self-hosted. Add one public hostname per published name: `cluster`, `homepage-cluster`, `uptime-kuma-cluster`, `beszel-cluster`, `adguard-home-cluster`, `home-assistant-cluster` (domain `freethegnomes.org`). Add an Allow policy, e.g. *Emails* = your address, with the One-time PIN or Google login method.
2. **Create the tunnel** (already done; the tunnel is `k3s-cluster`, id `acc42ed8-a734-4358-b9d3-679f16b7fbc0`):

   ```powershell
   cloudflared tunnel login                 # browser: pick freethegnomes.org; writes .cloudflared\cert.pem
   cloudflared tunnel create k3s-cluster    # writes C:\Users\<you>\.cloudflared\<TUNNEL-UUID>.json
   ```

   The name must match `tunnelName` in `fleet.yaml`. The JSON file is the tunnel's credential: anyone holding it can serve your hostnames.
3. **Seal the credentials** (namespace `cloudflare-tunnel`, name `cloudflare-tunnel-credentials`, key `credentials.json`):
   - Web UI: paste the full contents of the JSON file as the value of key `credentials.json`, then save the output as `infrastructure/cloudflare-tunnel-config/credentials.sealed.yaml`.
   - Or the CLI from Git Bash (needs `kubeseal`): `scripts/seal.sh cloudflare-tunnel cloudflare-tunnel-credentials infrastructure/cloudflare-tunnel-config/credentials.sealed.yaml credentials.json=@"$HOME/.cloudflared/<TUNNEL-UUID>.json"`

   Then `python scripts/lint.py`, commit and push. Keep the JSON out of the repo. Store it in a password manager and delete it from disk; you need it only to re-seal.
4. **DNS**, one record per name (each is a proxied CNAME to the tunnel):

   ```powershell
   $cf = "C:\Program Files (x86)\cloudflared\cloudflared.exe"
   foreach ($n in "cluster","homepage-cluster","uptime-kuma-cluster","beszel-cluster","adguard-home-cluster","home-assistant-cluster") {
     & $cf tunnel route dns k3s-cluster "$n.freethegnomes.org"
   }
   ```

   `cloudflared` can't delete records. Remove old ones (e.g. a `*.cluster` wildcard) in the DNS dashboard. Delete `.cloudflared\cert.pem` when done; it can manage your whole Cloudflare account, and `cloudflared tunnel login` recreates it.

## Verify

On the node:

```sh
kubectl -n cloudflare-tunnel get pods,sealedsecret,networkpolicy,resourcequota
kubectl -n cloudflare-tunnel logs deploy/cloudflare-tunnel | grep -i "registered tunnel connection"
```

On the PC: `cloudflared tunnel info k3s-cluster` lists the active connectors. Opening a public URL in a private window should show the Access login first, then the app.

| Symptom | Cause |
| --- | --- |
| `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` | Two-level name (`x.cluster.freethegnomes.org`); no free edge certificate. Use `x-cluster`. |
| Cloudflare 404 page / `http_status:404` | No rule for that hostname in the tunnel's `fleet.yaml` (or Fleet hasn't rolled it out yet) |
| Traefik `404 page not found` | No Ingress lists that host |
| Pods `ContainerCreating`, `secret "cloudflare-tunnel-credentials" not found` | The `github-infrastructure-cloudflare-tunnel-config` bundle hasn't deployed or the SealedSecret didn't decrypt (`kubectl -n cloudflare-tunnel describe sealedsecret`) |
| Pods `ImagePullBackOff`, `lookup registry-1.docker.io: Try again` | Node DNS problem, see [adguard-home.md](adguard-home.md#how-it-is-exposed) |

## Publishing another app

1. Check that the app has its own login or is fine behind Access alone. Also check that it doesn't hard-code its URL (like Speedtest Tracker) or check the Host header (Homepage needs `HOMEPAGE_ALLOWED_HOSTS`).
2. Add `<app>-cluster.freethegnomes.org` to the app's Ingress, in `spec.tls[].hosts` and as a second `spec.rules[]` entry (see `apps/uptime-kuma/ingress.yaml`).
3. Add a matching rule to the tunnel's `ingress:` list in `infrastructure/cloudflare-tunnel/fleet.yaml`, then run `python scripts/lint.py` and push.
4. Add the hostname to the Access application, then create the DNS record (`cloudflared tunnel route dns k3s-cluster <app>-cluster.freethegnomes.org`).

To unpublish, delete the DNS record and remove the host from the Ingress and the tunnel rules.

## Caveats

- **Access is the security boundary.** If the Access application is deleted or its policy loosened, every published app is open to the internet. **A public DNS record for a hostname missing from the Access app is public without a login.** Rancher is the whole cluster, and Homepage has no login of its own.
- **Home Assistant mobile app:** the companion app can't complete the Access login flow reliably. Either keep using the LAN URL on the phone, or add an Access policy for the app (service token or bypass rule for specific paths), which weakens the gate.
- **Rancher** keeps `https://k3s-node.home` as its server URL (what downstream agents and some links use). The public name is for using the UI only.
- cloudflared → Traefik uses `noTLSVerify`, because Traefik's certificate comes from the internal CA. This hop stays inside the cluster.
- Apps see Traefik/cloudflared as the client. The real client IP is in the `Cf-Connecting-Ip` / `X-Forwarded-For` headers (Home Assistant trusts `10.42.0.0/16` as proxies already).
- The chart only defines a liveness probe (`/ready` on port 2000) and no readiness probe. That's fine here, because nothing routes to the pods through a Service.
