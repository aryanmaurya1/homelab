# arr stack — Kubernetes plan

**Status: DEPLOYED** on the 2-node K3s cluster (`uno` 192.168.0.137, `duo` 192.168.0.191),
namespace **`arr`**. This is the canonical architecture + migration plan; the companion
[`arr_stack_setup.md`](arr_stack_setup.md) is the step-by-step build/wiring runbook.

> Supersedes the original migration log at [`../arr-stack-plan.md`](../arr-stack-plan.md)
> (kept for historical deploy dates/deviations).

## Purpose

A self-hosted media acquisition + library pipeline: request a movie/show, have it found,
downloaded over a VPN, imported into the shared media export, and served by Jellyfin.

## Tool inventory (7 workloads)

| Tool | Port | Role | Exposed |
|---|---|---|---|
| **Prowlarr** | 9696 | Indexer manager — holds torznab/newznab indexers, pushes them to Radarr/Sonarr | Ingress `prowlarr.lab.local` |
| **Radarr** | 7878 | Movie library manager — grabs, imports, renames movies | Ingress `radarr.lab.local` |
| **Sonarr** | 8989 | TV library manager — grabs, imports, renames series | Ingress `sonarr.lab.local` |
| **Qui** | 7476 | Alternative qBittorrent web UI | Ingress `qui.lab.local` |
| **Profilarr** | 6868 | Quality-profile / custom-format manager — syncs profiles into the *arr apps | Ingress `profilarr.lab.local` |
| **FlareSolverr** | 8191 | Stateless Cloudflare-challenge solver for Prowlarr | ClusterIP only (no UI) |
| **qBittorrent** | 8080 | Torrent download client, WireGuard VPN built-in | Ingress `qbittorrent.lab.local` + NodePort 30388 |

**Reused (not in this namespace):** Jellyfin in `ctnr` reads the same NFS export (`/data`).

**Removed:** Seerr (request frontend) was deployed then removed 2026-10 on request — the
`seerr` Deployment/Service/PVC and its ingress host are gone.

## Pipeline

```
User/client ─► Radarr/Sonarr ─► Prowlarr ─► indexers (Cloudflare ─► FlareSolverr)
                    │                │
                    │ grab           │ releases
                    ▼                ▼
              qBittorrent ◄──────────┘   (WireGuard VPN)
                    │
                    ▼ /data/downloads-arr/<category>
         Radarr/Sonarr import (hardlink + rename)
                    │
                    ▼ /data/movies, /data/tv  (NFS, shared with Jellyfin)
                 Jellyfin
```

- qBittorrent **downloads only**; Radarr/Sonarr **import** (hardlink + rename) into the library.
- Profilarr is a config side-channel (defines profiles/formats), not in the hot path.
- Qui only front-ends qBittorrent.

## Storage

| Volume | Backing | Size | Mount | Used by |
|---|---|---|---|---|
| `<app>-config-pvc` ×6 | Longhorn RWO | 1Gi | `/config` | prowlarr, radarr, sonarr, qui, profilarr, qbittorrent |
| `nfs-media` PV/PVC | static NFS `192.168.0.137:/mnt` (Retain) | 512Gi RWX | `/data` | radarr, sonarr, qbittorrent, qui |
| `nfs-media-duo` PV/PVC | static NFS `192.168.0.191:/root/nfs-data` (Retain) | 150Gi RWX | `/data-duo` | radarr, sonarr, qbittorrent, qui |

- FlareSolverr is stateless (no PVC).
- Downloads live under `/data/downloads-arr/` on the same NFS mount as the library, so imports
  are **hardlinks** (instant, no double disk usage, seeding preserved).

## Networking

- All app-to-app traffic via ClusterIP DNS: `<svc>.<ns>.svc.cluster.local` (`arr`).
- Ingress: single Traefik Ingress `arr`, hosts on plain `:80`:
  `prowlarr`, `radarr`, `sonarr`, `qui`, `profilarr`, `qbittorrent` `.lab.local`.
- `*.lab.local` must resolve to a node IP (DNS/Pi-hole).
- qBittorrent: WebUI NodePort auto-assigned **30388** (ingress uses the ClusterIP path).

## Conventions

| Topic | Value |
|---|---|
| PUID / PGID | 1000 (k8s; compose's 568 is docker-only) |
| UMASK | 002 (arr apps) / 022 (profilarr) |
| TZ | `Asia/Kolkata` |
| qBittorrent image | `ghcr.io/hotio/qbittorrent` with built-in s6 WireGuard |
| VPN | hotio built-in: `NET_ADMIN` cap, `wg0.conf` as Secret `qbittorrent-vpn` |
| Node placement | none (scheduler free) |

## VPN specifics (qBittorrent)

- env: `VPN_ENABLED=true`, `VPN_CONF=wg0`, `VPN_PROVIDER=generic`,
  `VPN_LAN_NETWORK=192.168.0.0/24,10.43.0.0/16`, `VPN_HEALTHCHECK_ENABLED=false`,
  `WEBUI_PORTS=8080/tcp,8080/udp`, `PRIVOXY_ENABLED=false`
- `capabilities: add: [NET_ADMIN]`
- **Sysctl workaround:** a short-lived privileged `busybox` init container sets
  `net.ipv4.conf.all.src_valid_mark=1` in the shared pod netns (pod-level `securityContext.sysctls`
  is kubelet-rejected as unsafe, and `/proc/sys` is a read-only sub-mount). Future hardening: add
  kubelet-arg `allowed-unsafe-sysctls=...` and drop the privileged init.
- Secret `qbittorrent-vpn` (key `wg0.conf`) is **not** in the manifests — apply it out-of-band so a
  directory re-apply can never clobber the real keys:
  ```bash
  kubectl -n arr create secret generic qbittorrent-vpn \
    --from-file=wg0.conf=<file> --dry-run=client -o yaml | kubectl apply -f -
  ```
- hotio's nft firewall drops non-tunnel INPUT, so **no torrent NodePort** is needed/exposed.

## Files

```
kubernetes/apps/arr/
  00-namespace.yaml        Namespace "arr"
  10-media-storage.yaml    2 static PVs (Retain, storageClassName: "") + 2 RWX PVCs
  20-flaresolverr.yaml     Deployment + ClusterIP 8191
  21-prowlarr.yaml         PVC + Deployment + ClusterIP 9696
  22-radarr.yaml           PVC + Deployment + ClusterIP 7878   (+ /data, /data-duo)
  23-sonarr.yaml           PVC + Deployment + ClusterIP 8989   (+ /data, /data-duo)
  24-seerr.yaml            (leftover manifest; workload removed from cluster)
  25-qui.yaml              PVC + Deployment + ClusterIP 7476   (+ /data, /data-duo)
  26-profilarr.yaml        PVC + Deployment + ClusterIP 6868
  27-qbittorrent.yaml      PVC + sysctl init + Deployment + NodePort svc
  80-ingress.yaml          1 Ingress (traefik), hosts on :80
```

## Out of scope

watchtower, dozzle, TLS, resource limits, HPA/network policies, deleting the old
`ctnr/qbittorrent` stack.
