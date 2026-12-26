# STATUS BRIEF

> ⚠️ FILE INI **GENERATED** oleh drift engine — jangan edit manual.
> Last sweep: **2026-12-26 16:43 UTC** · engine: `drift_engine v1`

**Sweep ini: 68 kartu dicek · ✅ 52 verified · ❌ 5 drift · ⚠️ 11 stale · ⏭️ 65 carry-forward (dalam jendela recheck)**

**Carry-forward 65 kartu** (terakhir dicek 2026-12-26 04:26): 16 terakhir VERIFIED, ⚠️ 9 masih belum sehat: `apk-ci-identity-no-content-engine` (STALE), `billing-label-cost-center-coverage` (STALE), `tripay-admin-routes-no-permission-guard` (STALE), `lottery-bq-flow-staging` (STALE), `tripay-prod-replica-alert-gmp` (STALE), `gmp-no-app-metrics-scrape` (STALE), `sa-companyend-bff-requires-auth` (STALE), `sa-companyend-cloudbuild-no-tls-bypass` (STALE), `sa-companyend-no-tls-bypass` (STALE)

## Per environment (sweep ini)

| Env | Verified | Drift | Stale |
|---|---|---|---|
| production | 36 | 4 | 6 |
| staging | 15 | 1 | 4 |
| both | 1 | 0 | 1 |

## ❌ Drift

- **`apk-download-url-production-dead-links`** (user-site, production): status: expect 404 got 200
  - claim: 7 dari 14 service usersite production (asia-southeast1) mem-set env APK_DOWNLOAD_URL menunjuk objek APK yang TIDAK ADA di bucket tokobuah-production.firebasestorage.app — bubble 'Unduh Aplikasi' tampil ke user tapi link download 404. Tenanta: cinasuper, dutaledak, kinsa1001, omsipit, padi808, tapakhoki, terbangwd. 5 tenant sehat (cinabotak, hambabet, ikn788/bangkithoki-release.apk, rumushoki, terios88), 2 UNSET (buah5758, pengenwd — pengenwd punya objek APK yatim).
  - kartu: `claims/check/apk-download-url-production-dead-links.yaml`
- **`sentinel-scan-targets-complete`** (meta, production): uncovered: expect [] got ['production-kinsa1001-http-forwarding-rule']
  - claim: Semua global HTTP LB production yang menerima traffic muncul di log http_load_balancer 7 hari terakhir (mekanisme scan 7-day sentinel hub)
  - kartu: `claims/meta/sentinel-scan-targets-complete.yaml`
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

- **`apk-ci-pipeline-staging-live`**: error tak terduga: 'field_path'
- **`ops-bulletin-scripts-in-git`**: repo tidak ada di host ini: hermes-deploy
- **`lottery-bq-flow-prod`**: error tak terduga: [Errno 2] No such file or directory: 'bq'
- **`ops-bulletin-cron-chain`**: repo tidak ada di host ini: hermes-deploy
- **`tripay-fe-cicd-triggers`**: Cloud Build API error: {'code': 403, 'message': 'The caller does not have permission', 'status': 'PERMISSION_DENIED'}
- **`tripay-metabase-prod-alive`**: error tak terduga: 'namespaces'
- **`staging-payment-mockup-public`**: curl gagal: 000curl: (35) TLS connect error: error:0A000126:SSL routines::unexpected eof while reading
- **`tripay-metabase-no-secret-tracked`**: repo tidak ada di host ini: company-deployment-key, tripay-sc
- **`tripay-open-prod-ratelimit-cf`**: tool 'cloudflare_ratelimit_rule' belum diimplementasi di engine
- **`tripay-staging-admin-bfla`**: tool 'tripay_authz_probe' belum diimplementasi di engine
- **`tripay-staging-callback-ssrf`**: tool 'tripay_authz_probe' belum diimplementasi di engine

## 📋 Fix-tracking (open items yang sedang di-follow)

- ✅ `amp-prod-origin-open` — Closed: probe HTTP langsung dari source non-Cloudflare ke Ingress AMP production (35.227.207.207) ditolak 403 
- ✅ `cost-scheduler-not-deployed` — Open: staging cost-scheduler (company-deployment-key/cost-scheduler) BELUM dideploy — 0 job Cloud Scheduler 's
- ⚠️ `ops-bulletin-scripts-in-git` — Semua script bulletin harian ter-track di git: `crawler/scripts/daily_fruit4d_bulletin.py` (commit 0eff16bc) +
- ✅ `staging-url-in-prod-bundle` — Open finding: JS bundle produksi dutaledak.online masih hardcode 'https://stagingtokobuah.xyz' (fallback canon
- ⏭️ `amp-base-image-policy` (carry: ?) — Dockerfile AMP (node:24.x) dan tenant-registry-go (golang:1.26 + distroless) tidak memakai stream base image E
- ⏭️ `amp-repos-no-secret-tracked` (carry: ?) — Repo AMP dan tenant-registry-go TIDAK mem-track berkas secret (0 file)
- ⏭️ `billing-label-cost-center-coverage` (carry: STALE) — Belum ada SATU PUN baris billing (mulai invoice 2026-11) yang membawa label cost-center=payment-gateway atau c
- ⏭️ `core-repos-no-secret-tracked` (carry: ?) — Repo inti (auth/transactional/backend-pg/game-engine/user-site/dataset/content/domain) TIDAK mem-track berkas 
- ⏭️ `gocrypto-x-lag` (carry: ?) — P1 (masih OPEN): golang.org/x/crypto masih < 0.58.1 di 7 dari 8 repo Go (devops-engine jauh di v0.25.0; whitel
- ⏭️ `gonet-x-lag` (carry: ?) — P1 (masih OPEN): golang.org/x/net versi deklarasinya masih < 0.62.0 di 7 dari 8 repo Go (audit, auth, connecto
- ⏭️ `no-latest-in-cdk` (carry: ?) — Open (P2): 52 baris manifest di working tree company-deployment-key masih memakai tag image :latest (prod+stag
- ⏭️ `node20-eol-dockerfiles` (carry: ?) — Open (P2): base image node:20 (EOL April 2026) masih dipakai di 8 baris Dockerfile lintas 4 repo (backend-pg, 
- ⏭️ `p0-secret-yaml-tracked` (carry: ?) — P0 (masih OPEN): 26 file 'secret.yaml*' masih ter-track di git repo company-deployment-key (12 production + 14
- ⏭️ `tripay-admin-routes-no-permission-guard` (carry: STALE) — OPEN (statis): seluruh route admin wl-be tidak memiliki deklarasi @RequirePermission — sistem permission ada (
- ⏭️ `tripay-fe-base-image-policy` (carry: ?) — Dockerfile tripay-fe memakai node:24 (bookworm-slim), bukan stream EOL (node <=22)
- ⏭️ `tripay-fe-no-secret-tracked` (carry: ?) — Repo tripay-fe (tokobuahorganization/tripay-fe) TIDAK mem-track berkas secret (0 file); hanya .env.example
- ⏭️ `tripay-sc-secrets-tracked` (carry: ?) — Open finding (P0-related): 4 berkas secret ter-track di git repo tripay-sc (secret.ts wl-be, wl-callback, wl-c
