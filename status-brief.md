# STATUS BRIEF

> ⚠️ FILE INI **GENERATED** oleh drift engine — jangan edit manual.
> Last sweep: **2026-12-24 03:49 UTC** · engine: `drift_engine v1`

**Sweep ini: 67 kartu dicek · ✅ 52 verified · ❌ 3 drift · ⚠️ 12 stale · ⏭️ 66 carry-forward (dalam jendela recheck)**

**Carry-forward 66 kartu** (terakhir dicek 2026-12-23 15:31): 16 terakhir VERIFIED, ⚠️ 10 masih belum sehat: `apk-ci-pipeline-staging-live` (STALE), `apk-download-url-production-dead-links` (DRIFTED), `ops-bulletin-scripts-in-git` (STALE), `lottery-bq-flow-prod` (STALE), `ops-bulletin-cron-chain` (STALE), `tripay-fe-cicd-triggers` (STALE), `tripay-metabase-prod-alive` (STALE), `sentinel-scan-targets-complete` (DRIFTED), `tripay-metabase-no-secret-tracked` (STALE), `tripay-open-prod-ratelimit-cf` (STALE)

## Per environment (sweep ini)

| Env | Verified | Drift | Stale |
|---|---|---|---|
| production | 38 | 2 | 3 |
| staging | 12 | 1 | 6 |
| both | 2 | 0 | 2 |

## ❌ Drift

- **`staging-openapi-and-docs-public`** (all-go, staging): status: expect 200 got 404
  - claim: Dokumentasi OpenAPI backend staging terbuka tanpa auth di https://dev.stagingtokobuah.xyz: /beapi/openapi.yaml (1,4 MB, 200), /authapi/openapi.yaml (150 KB, 200), /beapi/docs (200). Berisi route internal/admin, schema seluruh tabel DB live, model role (SUPERADMIN/ADMIN), skema HMAC, arsitektur (Kafka/Redis/backend-pg), kontak dev. Prod demobuah.online TIDAK terekspos (404 untuk /beapi/openapi.yaml, /authapi/openapi.yaml, /beapi/docs).
  - kartu: `claims/security/staging-openapi-and-docs-public.yaml`
- **`tripay-fe-prod-tripays-live`** (tripay-fe, production): status: expect salah satu [302, 200], got 403
  - claim: Backoffice tripay-fe reachable at https://poweronepay.tri-pays.com (DNS-only A 8.232.49.38, GCLB + IAP + Cloud Armor) — 302 ke login Google via VPN; host rebrand, paralel dengan poweronepay.vapay.site
  - kartu: `claims/surface/tripay-fe-prod-tripays-live.yaml`
- **`tripay-fe-vpn-gate-probe`** (tripay-fe, production): status: expect 302 got 403
  - claim: Rantai akses admin panel tripay-fe hidup: DNS poweronepay.tri-pays.com (DNS-only) → global ALB 8.232.49.38 → Cloud Armor tripay-fe-vpn-allowlist → IAP → Cloud Run tripay-fe. Dari vantage yang IP-nya di rule 1000, GET / = 302 (redirect IAP); dari luar allowlist = 403.
  - kartu: `claims/surface/tripay-fe-vpn-gate-probe.yaml`

## ⚠️ Stale (cek tidak bisa dijalankan)

- **`apk-ci-identity-no-content-engine`**: repo tidak ada di host ini: /root/tokobuah/user-site
- **`billing-label-cost-center-coverage`**: error tak terduga: [Errno 2] No such file or directory: 'bq'
- **`tripay-admin-routes-no-permission-guard`**: repo tidak ada di host ini: tripay-sc
- **`lottery-bq-flow-staging`**: error tak terduga: [Errno 2] No such file or directory: 'bq'
- **`tripay-prod-replica-alert-gmp`**: tool 'gcp_monitoring_metric_series' belum diimplementasi di engine
- **`gmp-no-app-metrics-scrape`**: error tak terduga: 'pattern'
- **`sa-companyend-bff-requires-auth`**: repo tidak ada di host ini: /root/tokobuah/superadmin-companyend
- **`sa-companyend-cloudbuild-no-tls-bypass`**: repo tidak ada di host ini: /root/tokobuah/superadmin-companyend
- **`sa-companyend-no-tls-bypass`**: repo tidak ada di host ini: /root/tokobuah/superadmin-companyend
- **`staging-payment-mockup-public`**: curl gagal: 000curl: (35) TLS connect error: error:0A000126:SSL routines::unexpected eof while reading
- **`tripay-staging-admin-bfla`**: tool 'tripay_authz_probe' belum diimplementasi di engine
- **`tripay-staging-callback-ssrf`**: tool 'tripay_authz_probe' belum diimplementasi di engine

## 📋 Fix-tracking (open items yang sedang di-follow)

- ✅ `amp-prod-origin-open` — Closed: probe HTTP langsung dari source non-Cloudflare ke Ingress AMP production (35.227.207.207) ditolak 403 
- ⚠️ `billing-label-cost-center-coverage` — Belum ada SATU PUN baris billing (mulai invoice 2026-11) yang membawa label cost-center=payment-gateway atau c
- ⚠️ `tripay-admin-routes-no-permission-guard` — OPEN (statis): seluruh route admin wl-be tidak memiliki deklarasi @RequirePermission — sistem permission ada (
- ⏭️ `amp-base-image-policy` (carry: ?) — Dockerfile AMP (node:24.x) dan tenant-registry-go (golang:1.26 + distroless) tidak memakai stream base image E
- ⏭️ `amp-repos-no-secret-tracked` (carry: ?) — Repo AMP dan tenant-registry-go TIDAK mem-track berkas secret (0 file)
- ⏭️ `core-repos-no-secret-tracked` (carry: ?) — Repo inti (auth/transactional/backend-pg/game-engine/user-site/dataset/content/domain) TIDAK mem-track berkas 
- ⏭️ `cost-scheduler-not-deployed` (carry: VERIFIED) — Open: staging cost-scheduler (company-deployment-key/cost-scheduler) BELUM dideploy — 0 job Cloud Scheduler 's
- ⏭️ `gocrypto-x-lag` (carry: ?) — P1 (masih OPEN): golang.org/x/crypto masih < 0.58.1 di 7 dari 8 repo Go (devops-engine jauh di v0.25.0; whitel
- ⏭️ `gonet-x-lag` (carry: ?) — P1 (masih OPEN): golang.org/x/net versi deklarasinya masih < 0.62.0 di 7 dari 8 repo Go (audit, auth, connecto
- ⏭️ `no-latest-in-cdk` (carry: ?) — Open (P2): 52 baris manifest di working tree company-deployment-key masih memakai tag image :latest (prod+stag
- ⏭️ `node20-eol-dockerfiles` (carry: ?) — Open (P2): base image node:20 (EOL April 2026) masih dipakai di 8 baris Dockerfile lintas 4 repo (backend-pg, 
- ⏭️ `ops-bulletin-scripts-in-git` (carry: STALE) — Semua script bulletin harian ter-track di git: `crawler/scripts/daily_fruit4d_bulletin.py` (commit 0eff16bc) +
- ⏭️ `p0-secret-yaml-tracked` (carry: ?) — P0 (masih OPEN): 26 file 'secret.yaml*' masih ter-track di git repo company-deployment-key (12 production + 14
- ⏭️ `staging-url-in-prod-bundle` (carry: VERIFIED) — Open finding: JS bundle produksi dutaledak.online masih hardcode 'https://stagingtokobuah.xyz' (fallback canon
- ⏭️ `tripay-fe-base-image-policy` (carry: ?) — Dockerfile tripay-fe memakai node:24 (bookworm-slim), bukan stream EOL (node <=22)
- ⏭️ `tripay-fe-no-secret-tracked` (carry: ?) — Repo tripay-fe (tokobuahorganization/tripay-fe) TIDAK mem-track berkas secret (0 file); hanya .env.example
- ⏭️ `tripay-sc-secrets-tracked` (carry: ?) — Open finding (P0-related): 4 berkas secret ter-track di git repo tripay-sc (secret.ts wl-be, wl-callback, wl-c
