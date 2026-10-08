# arr-stack → Kubernetes migration plan

**Status: DEPLOYED 2026-10-08, VPN LIVE 2026-10-09** — all 8 workloads Running (0 restarts),
9 PVCs Bound, 7 ingress hosts responding (200/303/307), real WireGuard conf applied out-of-band,
old `ctnr/qbittorrent` untouched.
Deviations from the original draft are folded in below (VPN_LAN_NETWORK, sysctl init,
placeholder keys) — see "qbittorrent specifics" and the changelog at the end.

Target: new namespace **`arr`** on the 2-node K3s cluster (`uno` 192.168.0.137, `duo` 192.168.0.191).
Source of truth for compose parity: `stacks/arr-stack/docker-compose.yaml`.

## Decisions (locked)

| Topic | Decision |
|---|---|
| Scope | prowlarr, radarr, sonarr, seerr, qui, profilarr, flaresolverr, qbittorrent (8 workloads) |
| jellyfin | **Reused** from `ctnr` (`jellyfin-config-pvc`, `/data` ← `192.168.0.137:/mnt`) — not redeployed |
| watchtower, dozzle | Skipped (cluster-wide ops tools) |
| qbittorrent image | `ghcr.io/hotio/qbittorrent:release-5.1.2` (compose parity, built-in s6 VPN) |
| VPN mechanism | hotio built-in: `NET_ADMIN` cap, wg conf as Secret |
| VPN credentials | **Placeholder** `wg0.conf` for now; pod runs with VPN down (`VPN_HEALTHCHECK_ENABLED=false`) until real conf is applied |
| VPN_LAN_NETWORK | `192.168.0.0/24,10.43.0.0/16` — pod CIDR `10.42.0.0/16` omitted (already the connected route; hotio's `ip route add` under `set -e` dies on `File exists`), service CIDR kept so ClusterIP traffic doesn't follow wg0's default |
| Old `ctnr/qbittorrent` | Left running, untouched |
| Exposure | Traefik **Ingress** `*.lab.local`, plain `:80` (matches flame/immich) |
| qbittorrent exposure | Ingress for WebUI **+ NodePort 6881 TCP/UDP** (31681) |
| Config PVCs | 7 new, longhorn RWO **1Gi** each |
| PUID/PGID | **1000** (k8s convention; compose's 568 is docker-only) |
| TZ | `Asia/Kolkata` (cluster convention) |
| Media mounts | `/data` → `192.168.0.137:/mnt` (same export jellyfin reads) + `/data-duo` → `192.168.0.191:/root/nfs-data` |
| Downloads dir | `/data/downloads-arr` (old qbit writes `/mnt` root — no collision) |
| qbit config | Fresh PVC (no migration from lscr config) |
| Node placement | No pinning |
| PVC sizes | 1Gi each, expandable on longhorn |
| Manifest layout | `kubernetes/apps/arr/*.yaml`, one file per app |

## Volume inventory (8 PVCs in `arr`)

| PVC | Storage | Size | Mount | Used by |
|---|---|---|---|---|
| `prowlarr-config-pvc` | longhorn | 1Gi | `/config` | prowlarr |
| `radarr-config-pvc` | longhorn | 1Gi | `/config` | radarr |
| `sonarr-config-pvc` | longhorn | 1Gi | `/config` | sonarr |
| `seerr-config-pvc` | longhorn | 1Gi | `/app/config` | seerr |
| `qui-config-pvc` | longhorn | 1Gi | `/config` | qui |
| `profilarr-config-pvc` | longhorn | 1Gi | `/config` | profilarr |
| `qbittorrent-config-pvc` | longhorn | 1Gi | `/config` | qbittorrent |
| `nfs-media-pvc` (+ PV `nfs-media-pv` → `137:/mnt`, 512Gi) | static NFS | 512Gi | `/data` | radarr, sonarr, qbittorrent, qui |
| `nfs-media-duo-pvc` (+ PV `nfs-media-duo-pv` → `191:/root/nfs-data`, 150Gi) | static NFS | 150Gi | `/data-duo` | radarr, sonarr, qbittorrent, qui |

flaresolverr: stateless, no PVC.

## Files to create

```
kubernetes/apps/arr/
  00-namespace.yaml        Namespace "arr"
  10-media-storage.yaml    2 static PVs (Retain, storageClassName: "") + 2 RWX PVCs
  20-flaresolverr.yaml     Deployment + ClusterIP 8191
  21-prowlarr.yaml         PVC + Deployment + ClusterIP 9696
  22-radarr.yaml           PVC + Deployment + ClusterIP 7878   (+ /data, /data-duo)
  23-sonarr.yaml           PVC + Deployment + ClusterIP 8989   (+ /data, /data-duo)
  24-seerr.yaml            PVC + Deployment + ClusterIP 5055   (readiness probe /api/v1/status)
  25-qui.yaml              PVC + Deployment + ClusterIP 7476   (+ /data, /data-duo)
  26-profilarr.yaml        PVC + Deployment + ClusterIP 6868
  27-qbittorrent.yaml      PVC + Secret(wg0 placeholder) + Deployment + NodePort svc
  80-ingress.yaml          1 Ingress (traefik class), 7 hosts on :80
```

## qbittorrent specifics (new, VPN)

- env: `PUID/PGID=1000`, `UMASK=002`, `TZ`, `WEBUI_PORTS=8080/tcp,8080/udp`,
  `VPN_ENABLED=true`, `VPN_CONF=wg0`, `VPN_PROVIDER=generic`,
  `VPN_LAN_NETWORK=192.168.0.0/24,10.42.0.0/16,10.43.0.0/16`,
  `VPN_LAN_LEAK_ENABLED=false`, `VPN_EXPOSE_PORTS_ON_LAN=`, `VPN_AUTO_PORT_FORWARD=`,
  `VPN_PORT_REDIRECTS=`, `VPN_FIREWALL_TYPE=auto`, `VPN_HEALTHCHECK_ENABLED=false`,
  `VPN_NAMESERVERS=wg`, `PRIVOXY_ENABLED=false`
- `capabilities: add: [NET_ADMIN]`
- **Sysctl workaround**: hotio's `init-wireguard` aborts unless
  `net.ipv4.conf.all.src_valid_mark=1` (rp_filter=strict guard) and the compose file also sets
  `net.ipv6.conf.all.disable_ipv6=1`. Pod-level `securityContext.sysctls` is rejected by the
  kubelet (unsafe sysctl, no `--allowed-unsafe-sysctls`), and `/proc/sys` is a **read-only**
  sub-mount in normal containers (seccomp blocks remounting it). Resolution: a short-lived
  **privileged init container** (`busybox:1.37`) sets both sysctls in the shared pod netns.
  Future hardening: add kubelet-arg `allowed-unsafe-sysctls=net.ipv4.conf.all.src_valid_mark,net.ipv6.conf.all.disable_ipv6`
  on both k3s nodes, then switch to pod `securityContext.sysctls` and drop the privileged init.
- Secret `qbittorrent-vpn` (key `wg0.conf`, placeholder) mounted read-only at `/config/wireguard/`
- Service: ports 8080/TCP (auto NodePort, ClusterIP path used by ingress) + 6881/TCP+UDP fixed NodePort **31681**
- Actual WireGuard conf applied later out-of-band:
  `kubectl -n arr create secret generic qbittorrent-vpn --from-file=wg0.conf=<file> --dry-run=client -o yaml | kubectl apply -f -`

## Ingress hosts (plain :80, class `traefik`)

`prowlarr.lab.local`, `radarr.lab.local`, `sonarr.lab.local`, `seerr.lab.local`,
`qui.lab.local`, `profilarr.lab.local`, `qbittorrent.lab.local`

flaresolverr stays ClusterIP-only (indexer-side helper for prowlarr).

## Post-deploy runtime wiring (not manifests)

1. radarr root folder `/data/movies`, sonarr `/data/tv` (whatever the export actually uses)
2. *arr download client → `http://qbittorrent.arr.svc.cluster.local:8080`
3. prowlarr → radarr/sonarr (`http://radarr.arr.svc...:7878`), flaresolverr proxy → `http://flaresolverr.arr.svc:8191`
4. seerr → `http://jellyfin.ctnr.svc.cluster.local:8096` + radarr/sonarr/… in `arr`
5. profilarr → *arr instances (TBD)
6. qui → points at one of the qbittorrent instances (decide: new `arr` one)
7. DNS: `*.lab.local` must resolve to a node IP (already true for `flame.lab.local`)
8. ~~Replace placeholder `wg0.conf`~~ ✅ **done 2026-10-09** — real conf applied out-of-band
   (`kubectl -n arr create secret generic qbittorrent-vpn --from-file=wg0.conf=…`); the Secret
   was **removed from the manifest** so directory re-applies can never clobber the keys.
   Verified: tunnel up, egress `169.150.223.218` (Amsterdam/DataCamp), unbound DNS resolving
   via `127.0.0.1`, ingress WebUI still 200 with firewall active. IPv6 tests fail by design
   (`AllowedIPs` has no `::/0` — add it if IPv6-through-tunnel is wanted).

## Verification checklist (all passed 2026-10-08)

- [x] 8/8 pods Running, 0 restarts; 9 PVCs Bound (7 longhorn + 2 NFS)
- [x] All 7 ingress hosts respond via both node IPs (`prowlarr…qbittorrent.lab.local`)
- [x] qbit WebUI up (`localhost:8080` → 200, ClusterIP → 200); init-wireguard completes,
      nft firewall installed; ping/IP-lookup fail as expected with the placeholder peer
      (VPN_HEALTHCHECK_ENABLED=false keeps the container alive)
- [x] `/data` in radarr is byte-identical listing to jellyfin's `/data`; `/data-duo` readable
- [x] `/data/downloads-arr` created, owned `hotio:hotio`; old `ctnr/qbittorrent` untouched
- [ ] LAN → qbit WebUI NodePort with a *real* VPN up (needs real wg conf; ingress path works now)
      → **real conf in place; ingress confirmed 200 post-VPN.** LAN→6881 remains blocked by
      hotio INPUT policy until `VPN_EXPOSE_PORTS_ON_LAN` is set (by design).

## Build-time fixes (deviations discovered during deploy)

1. **Sysctl guard** — hotio aborts unless `net.ipv4.conf.all.src_valid_mark=1`; pod
   `securityContext.sysctls` is kubelet-rejected (unsafe) and `/proc/sys` is a read-only
   sub-mount (seccomp blocks remount) → **privileged busybox init container**.
2. **IPv6 sysctl dropped** — compose's `net.ipv6.conf.all.disable_ipv6=1` makes wg-quick fail
   (`IPv6 is disabled on nexthop device`); hotio only warns, so it's omitted.
3. **Placeholder wg0.conf must parse** — `REPLACE_ME…` keys fail base64 parsing and crash the
   container; replaced with syntactically valid random keys (`10.255.255.2/32`, endpoint
   `127.0.0.1:51820`) so the pod starts with the tunnel up-but-unusable.
4. **VPN_LAN_NETWORK** — including `10.42.0.0/16` crashes init-wireguard (`ip route add` under
   `set -e` → `File exists` since it's the pod's connected route); final value
   `192.168.0.0/24,10.43.0.0/16`.
5. **NodePort 6881 vs nft firewall** — hotio's INPUT policy drops non-tunnel traffic; while the
   VPN is up, LAN→6881 is blocked (WebUI 8080 is explicitly allowed on eth0, ingress works).
   If LAN torrent ingress is wanted later: `VPN_EXPOSE_PORTS_ON_LAN=6881/tcp,6881/udp`.

## Out of scope

watchtower, dozzle, deleting old `ctnr/qbittorrent`, TLS, resource limits, HPA/network policies.
