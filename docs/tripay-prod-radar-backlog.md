# Radar production tripay — backlog cek yang butuh tool engine baru

> Konteks: 3 service payment gateway production — `tripay-sc` (GKE prod-core-cluster ns/tripay),
> `tripay-fe` (Cloud Run di belakang ALB + Cloud Armor + IAP), `3pay-panel` (3 Cloud Run `fe-3pay-*`).
> Kartu yang SUDAH bisa jalan dengan tool existing (2026-12-02):
> `tripay-prod-services-alive`, `tripay-open-public-200`, `tripay-fe-vpn-gate-probe`,
> `3pay-{superadmin,merchant,reseller}-run-app-closed`, `tripay-fe-armor-policy-attached`,
> `tripay-origin-lock-coverage`, `tripay-sc-no-secret-tracked`.
> Item di bawah = mata yang belum ada. Semua butuh fungsi cek baru di
> `claims/check/drift_engine.py` (owner: engine maintainer / DevOps; repo `infra-stuff`, branch `main`).

| # | Cek | Kenapa penting | Tool baru yang dibutuhkan |
| --- | --- | --- | --- |
| 1 | **Egress NAT = `34.126.148.104`** (+ cadangan `34.124.192.178`) | Whitelist vendor payment tergantung IP ini; kalau NAT berubah, callback vendor berhenti masuk TANPA error di sisi kita. Keinginan paling mahal di radar ini | `gcp_cloud_nat_ips` (router + NAT config → daftar natIP, project `tokobuah-production`) |
| 2 | **Ingress Cloud Run tetap `internal-and-cloud-load-balancing`** untuk `tripay-fe`, `fe-3pay-merchant/reseller/superadmin` | Satu flip ingress → `*.run.app` terbuka publik. Kartu probe 404 kena juga, tapi cek config menangkapnya sebelum DNS/payload disebar | `gcp_run_ingress` (describe per service → nilai annotation) |
| 3 | **IAM/IAP: tanpa `allUsers`/`allAuthenticatedUsers`** di resource IAP tripay-fe | Gate kedua panel admin; IAP dicabut = panel butuh cuma app login | `gcp_iam_binding_absent` (resource + member pattern) |
| 4 | **Integritas daftar NAMA env key** per Cloud Run service + configmap ns/tripay | Pelajaran insiden 2026-11-30 (AGENTS.md §10): `--set-env-vars` REPLACE seluruh map; key hilang diam-diam | `gcp_run_env_keys` (daftar nama key, bukan nilai — §5) |
| 5 | **Mongo `tripay-admin` terhapus + PITR/backup aktif** | User tulis sementara untuk seed; password-nya sempat ke-paste ke chat Telegram 2026-12-01 — jangan tunggu expiry 4 Des | `atlas_db_user_absent` / `atlas_backup_enabled` (Atlas API, kredensial via env hub) |
| 6 | **DNS-only mapping `poweronepay.tri-pays.com` → `8.232.49.38`** | Kalau ternproksi Cloudflare, Cloud Armor melihat IP Cloudflare → semua user kena 403; sebaliknya open/api HARUS tetap proxied | `dns_record_ip_and_flatten` (dig A + deteksi IP Cloudflare) |
| 7 | **Spike kegagalan verifikasi signature callback** (`tripay-callback`) | Spike = percobaan forgery notifikasi deposit atau vendor config drift — pola F1 CRITICAL mockup staging jangan terulang di production | `log_error_rate` (Cloud Logging query per interval, threshold) |
| 8 | **Probe eksternal "dari luar harus 403"** untuk poweronepay | Kartu `tripay-fe-vpn-gate-probe` berjalan dari vantage internal; deteksi allowlist bocor butuh vantage di luar allowlist | vantage eksternal (VM non-allowlisted / probe service publik) |

## Klarifikasi anomali (2026-12-02)

- **`vapay.site` dikosongkan = disengaja (konfirmasi owner)**. Diverifikasi bersih 2026-12-02:
  8 subdomain (apex, www, poweronepay, open, api, sandbox-open, app, admin) A/AAAA semuanya
  kosong; yang tersisa hanya NS zone di Cloudflare (zone masih parkir, tidak dihapus).
  Domain aktif kini `*.tri-pays.com`. Runbook `docs/tripay-domain-change-runbook.md`
  sudah di-update dengan status cutover.
- **`35.219.23.131` teridentifikasi**: static IP `jkt-vpn-gateway-ip`, IN_USE oleh VM
  `jkt-vpn-gateway` (asia-southeast2-a, project `tokobuah-staging-499001`) = egress gateway
  VPN **profil Jakarta** (self-managed). Jadi rule 1000 = 2 IP VPN Singapore + 1 IP VPN
  Jakarta, semuanya egress developer — bukan IP hub/engine. Implikasi kartu
  `tripay-fe-vpn-gate-probe`: egress engine (VM hub `34.87.88.43` / NAT staging
  `34.21.205.254`) TIDAK ada di allowlist → probe dari engine kemungkinan besar 403.
