# arr stack — setup & wiring

Build/deploy + post-deploy wiring runbook for the **`arr`** namespace.
Architecture and rationale: [`arr_stack_plan.md`](arr_stack_plan.md).

## 1. Prerequisites

- K3s cluster up, `kubectl` context set; Longhorn + NFS available.
- NFS exports reachable: `192.168.0.137:/mnt` (`/data`) and `192.168.0.191:/root/nfs-data` (`/data-duo`).
- `*.lab.local` resolves to a node IP (ingress).
- WireGuard `wg0.conf` from your VPN provider (for qBittorrent).

## 2. Deploy manifests

```bash
kubectl apply -f kubernetes/apps/arr/00-namespace.yaml
kubectl apply -f kubernetes/apps/arr/10-media-storage.yaml
kubectl apply -f kubernetes/apps/arr/2*.yaml          # apps + PVCs
kubectl apply -f kubernetes/apps/arr/80-ingress.yaml
```

Apply the real WireGuard config out-of-band (never clobber via re-apply):

```bash
kubectl -n arr create secret generic qbittorrent-vpn \
  --from-file=wg0.conf=<file> --dry-run=client -o yaml | kubectl apply -f -
```

Check rollout:

```bash
kubectl -n arr get pods,pvc,ingress
```

## 2.1 Add an app

`kubernetes/apps/arr/NN-<app>.yaml` (PVC + Deployment + ClusterIP) and add its host to
`80-ingress.yaml`. New downloads go under `/data/downloads-arr/<category>`.

## 3. Post-deploy wiring (order matters)

### 3.1 qBittorrent categories → downloads dir

qBittorrent's per-category save paths decide *where* torrents land. Empty save path falls back
to the global default (`/data/others` in the hotio default), which drops partial torrents into
the media library — **wrong**. Set explicit paths:

> WebAPI ≥ 2.11 renamed the edit param from `name` to **`category`**.
> From inside the qBittorrent pod (localhost auth is bypassed):

```bash
QP=$(kubectl -n arr get pod -l app=qbittorrent -o jsonpath='{.items[0].metadata.name}')
kubectl -n arr exec "$QP" -- sh -c '
curl -s -X POST http://localhost:8080/api/v2/torrents/editCategory -d "category=movies&savePath=/data/downloads-arr/movies"
curl -s -X POST http://localhost:8080/api/v2/torrents/editCategory -d "category=tv&savePath=/data/downloads-arr/tv"
curl -s -X POST http://localhost:8080/api/v2/torrents/editCategory -d "category=prowlarr&savePath=/data/downloads-arr/prowlarr"
curl -s http://localhost:8080/api/v2/torrents/categories'
```

### 3.2 Radarr / Sonarr root folders

Root folder = destination Radarr/Sonarr import into. Must exist and be the same filesystem as
downloads for hardlinks.

```bash
RP=$(kubectl -n arr get pod -l app=radarr -o jsonpath='{.items[0].metadata.name}')
RKEY=$(kubectl -n arr exec "$RP" -- sed -n 's:.*<ApiKey>\(.*\)</ApiKey>.*:\1:p' /config/config.xml)
# Radarr: /data/movies (and optionally /data-duo)
kubectl -n arr exec "$RP" -- curl -s -X POST -H "X-Api-Key: $RKEY" \
  -H 'Content-Type: application/json' http://localhost:7878/api/v3/rootfolder \
  -d '{"path":"/data/movies"}'

SP=$(kubectl -n arr get pod -l app=sonarr -o jsonpath='{.items[0].metadata.name}')
SKEY=$(kubectl -n arr exec "$SP" -- sed -n 's:.*<ApiKey>\(.*\)</ApiKey>.*:\1:p' /config/config.xml)
# Sonarr: /data/tv
kubectl -n arr exec "$SP" -- curl -s -X POST -H "X-Api-Key: $SKEY" \
  -H 'Content-Type: application/json' http://localhost:8989/api/v3/rootfolder \
  -d '{"path":"/data/tv"}'
```

Also set in the UI/API: **Settings → Media Management → Use Hardlinks instead of Copy**
(`copyUsingHardlinks: true`) for both apps.

### 3.3 Download client (qBittorrent) in Radarr/Sonarr

Settings → Download Clients → qBittorrent:

| Field | Value |
|---|---|
| Host | `qbittorrent.arr.svc.cluster.local` |
| Port | `8080` |
| Category | `movies` (Radarr) / `tv` (Sonarr) |
| Imported category | blank (keep seeding) |

The category string must match the qBittorrent category from 3.1.

### 3.3b Prowlarr → indexer proxy (FlareSolverr)

Prowlarr → Settings → Indexers → FlareSolverr proxy:
`http://flaresolverr.arr.svc.cluster.local:8191` (no API key), tag indexers that need it.
FlareSolverr has **no web UI** — API-only.

### 3.4 Prowlarr → Radarr/Sonarr (Apps)

Prowlarr **Settings → Apps → Add Application** for each *arr. Prowlarr pushes indexers to them.

| Field | Value |
|---|---|
| Radarr URL | `http://radarr.arr.svc.cluster.local:7878` |
| Sonarr URL | `http://sonarr.arr.svc.cluster.local:8989` |
| API key | from each app's Settings → General |
| Prowlarr Server | `http://prowlarr.arr.svc.cluster.local:9696` |
| Sync Level | Full Sync |

### 3.4 Download client in Prowlarr (optional)

Prowlarr can push qBittorrent to the *arr apps: host `qbittorrent.arr.svc.cluster.local:8080`,
category per app (`movies` / `tv`).

### 3.5 Profilarr → Radarr / Sonarr

Open `profilarr.lab.local`, add connections (server-side, ClusterIP DNS):

- Radarr: `http://radarr.arr.svc.cluster.local:7878` + Radarr API key
- Sonarr: `http://sonarr.arr.svc.cluster.local:8989` + Sonarr API key

Import a profile/format set; Profilarr syncs quality profiles + custom formats to both apps.

### 3.6 Jellyfin

Jellyfin (`ctnr`) already reads the same `/data` export. Ensure its libraries point at the same
`/data/movies` and `/data/tv` Radarr/Sonarr import into.

### 3.7 Hardlinks

In **Radarr/Sonarr → Settings → Media Management**, enable **Use Hardlinks instead of Copy**.
Because downloads and library share the NFS mount, imports are instant hardlinks and qBittorrent
keeps seeding.

## 4. Verification

```bash
kubectl -n arr get pods,pvc,ingress
# qBittorrent categories point under /data/downloads-arr
kubectl -n arr exec deploy/qbittorrent -- curl -s http://localhost:8080/api/v2/torrents/categories
# hardlink proof (links=2) after an import
kubectl -n arr exec deploy/radarr -- ls -l /data/movies
```

- [ ] all pods Running, config PVCs Bound (Longhorn), NFS PVCs Bound
- [ ] all ingress hosts respond on `:80`
- [ ] qBittorrent tunnel up; egress IP = VPN provider
- [ ] Prowlarr indexers sync to Radarr/Sonarr
- [ ] a test grab imports and hardlinks (link count 2) into `/data/movies` / `/data/tv`

## 5. Troubleshooting

**`Could not find a part of the path '/data/movies/<Title> (Year)'` in Radarr/Sonarr**
- The import destination root folder didn't exist / wasn't configured when the import ran.
  Verify root folders (§3.2) exist and are writable by uid 1000.
- Also check the download actually landed under `/data/downloads-arr`, not `/data/others`
  (empty category save path → wrong dir; see §3.1).
- Force a re-check: `POST /api/v3/command {"name":"RefreshMonitoredDownloads"}`.

**Torrents landing in the wrong folder** — see §3.1 (category save paths).

**qBittorrent WebUI unreachable but tunnel up** — hotio drops non-tunnel INPUT; WebUI on 8080 is
explicitly allowed, torrent ports are not (by design). Do not add a torrent NodePort.

**Re-applying manifests** — `kubectl apply` of the directory will re-create Seerr from
`24-seerr.yaml`. Remove that file if the app is not wanted.
