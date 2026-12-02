# Runbook: Ganti Domain Production — tripay (payment gateway)

> Kasus: `vapay.site` → `tri-pays.com` (keputusan management 2026-12-01).
> Pola runbook ini berlaku untuk **kasus ganti domain berikutnya juga** — ganti nilai domain,
> strukturnya sama.
>
> **STATUS 2026-12-02 — cutover SUDAH terjadi**: domain aktif kini `*.tri-pays.com`
> (`poweronepay` DNS-only → ALB `8.232.49.38`; `open`/`api` proxied Cloudflare). Record
> `vapay.site` dikosongkan secara disengaja (konfirmasi owner; diverifikasi bersih 2026-12-02
> — 8 subdomain A/AAAA kosong, hanya NS zone tersisa di Cloudflare, zone belum dihapus).
> Bagian "vapay.site tetap hidup paralel" di bawah sudah tidak berlaku; pola runbook tetap
> berlaku untuk kasus ganti domain berikutnya.
>
> Keputusan owner (2026-12-01):
> - **`vapay.site` tetap hidup paralel** sampai aba-aba cutover owner (bukan cutover keras).
> - Zone `tri-pays.com` **sudah aktif di akun Cloudflare owner** (dipindah dari akun lain;
>   sebelum cutover pastikan NS sudah pindah penuh & zona tidak lagi di akun lama).
> - Dua fase: **Tahap 1 Pre-Stage** (tambah domain baru di samping, `vapay.site` tak tersentuh)
>   → **Tahap 2 Cutover** (flip `HOST`, < 5 menit, tunggu aba-aba).

## Yang TIDAK perlu diubah (periksa, jangan sentuh)

| Komponen | Kenapa aman |
| --- | --- |
| **MongoDB Atlas** (`prod-tripay`, cluster PSC, user DB, backup/PITR) | Tidak ada keterikatan domain. DB tidak berubah sama sekali |
| **`tripay-key-pg-enc` + JWT key** (Secret Manager → K8s Secret) | Enkripsi data tidak terkait domain |
| **ILB `tripay-be-internal`** 10.20.16.66 + NetworkPolicy/firewall source | IP internal, bebas domain |
| **Cloud NAT egress** 34.126.148.104 (+ cadangan 34.124.192.178) | Whitelist IP di vendor TIDAK perlu diganti |
| **Kode `tripay-sc`** (semua service) | Semua hostname di-derive dari env `HOST` — nol perubahan kode |
| **Manifest staging** (`company-deployment-key/staging/tripay/`) | Staging memakai `*.iknstaging.com`, bukan `vapay.site` |
| **BackendConfig / Cloud Armor policy** | Terpasang per backend service, bukan per host |

---

## Kartu perubahan

Format: satu kartu = satu titik perubahan. `Owner` = pelaksana; `Repo/Path` = fisik perubahan;
`Verifikasi` = bukti sehat setelah aksi.

### K-1 · Cloudflare zone & DNS `tri-pays.com`

- **Owner**: owner + DevOps (CF_TOKEN scope zone `tri-pays.com`: Zone:Read, DNS:Edit, Zone Settings:Edit)
- **Repo/Path**: `company-deployment-key/production/payment-gateway/cloudflare/`
  (adaptasi `cf-vapay-zone.sh`, `cf-vapay-records.sh`, `cf-vapay-origin-cert.sh` → versi `tri-pays`)
- **Aksi**:
  1. Pastikan zone sudah di akun Cloudflare tujuan (NS `emerie/aiden` aktif, bukan parkir `/lander`).
  2. Baseline zona: SSL mode **Full (strict)**, always-HTTPS, null MX + SPF `-all` + DMARC reject
     (anti-spoofing email, salin pola `vapay.site`).
  3. Proxied A records → **34.120.86.166** (ingress GKE tripay): `api`, `api-dev`, `open`,
     `sandbox-open`, `cb`.
  4. Proxied A records → **34.111.236.193** (LB panel 3Pay): `app`, `admin`, `agent`.
  5. `poweronepay` → 8.232.49.38 **DNS-only** (awan abu-abu — LIHAT K-6; jangan diproxy).
- **Verifikasi**: `dig +short` tiap host balik IP Cloudflare; `curl -sI https://api.tri-pays.com/healthz`
  tetap 403 sampai K-2/K-3 selesai (origin lock → yang belum bawa sertifikat valid ditolak).

### K-2 · Cloudflare Origin CA certificate (domain baru)

- **Owner**: DevOps
- **Repo/Path**: script origin-cert versi `tri-pays` (folder yang sama dengan K-1) → K8s Secret
  `tripay-origin-tls` di namespace `tripay`, cluster `prod-core-cluster` (project `tokobuah-production`)
- **Aksi**: buat Origin CA cert untuk `tri-pays.com` + `*.tri-pays.com` (validity 15 thn), lalu
  `kubectl create secret tls` (nilai tidak pernah di-print).
- **Verifikasi**: `kubectl get secret tripay-origin-tls -n tripay` ada; handshake TLS dari Cloudflare
  sukses (log LB tidak ada 526/525).

### K-3 · GKE Ingress (tambah host + tls, JANGAN dihapus-buat-ulang)

- **Owner**: DevOps
- **Repo/Path**: `company-deployment-key/production/tripay/k8s/ingress.yaml`
- **Aksi**:
  - **Tahap 1 (pre-stage)**: TAMBAH 5 host `*.tri-pays.com` di `spec.tls` (secret `tripay-origin-tls`,
    disandingkan `vapay-origin-tls`) + 5 rule host baru → backend service yang sama
    (`tripay-be-service` / `tripay-open-service` / `tripay-callback-service`).
  - **Tahap 2 (cutover)**: opsional hapus host `vapay.site` setelah periode overlap selesai.
  - ⚠️ **Edit in-place** (`kubectl apply`), jangan hapus + buat ulang: nama URL map dipakai
    alert 5xx (K-7); recreate mengganti nama → alert mati diam-diam.
- **Verifikasi**: `kubectl get ingress tripay-ingress -n tripay` (IP tetap 34.120.86.166),
  semua host baru `200` di `/healthz` lewat Cloudflare; `kubectl diff` kosong setelah commit.

### K-4 · ConfigMap `HOST` (flip satu nilai — inti cutover)

- **Owner**: DevOps
- **Repo/Path**: `company-deployment-key/production/tripay/k8s/configmap.yaml`
- **Aksi**:
  - Tahap 1: tidak berubah (kode masih satu `HOST` aktif).
  - Tahap 2 (cutover): `HOST: "https://api.tri-pays.com"`, perbaiki komentar "Domain ... final",
    lalu rolling restart `tripay-be`, `tripay-open`, `tripay-callback`, `tripay-cron`
    (be/open/callback zero-downtime; cron jeda ~20–35 s, strategi Recreate).
- **Turunan otomatis di kode** (informatif — tidak perlu edit):
  - `app/wl-be/src/common/config/constants.ts` → `baseDomain`, `API_HOSTNAME`, `APIDEV_HOSTNAME`,
    `FIXED_SUB` (`app`/`loader`/`iframe`/`docs`), WebAuthn rpID (`app/wl-be/src/common/helper/2fa.ts`).
  - `shared/src/common/helper/generateOrderId.ts:14` → **prefix order-ID baru** =
    5 hex pertama sha256(`tri-pays.com`). Order lama tetap terbaca dengan prefix lama.
- **Verifikasi**: `/healthz` 200; login panel sukses; transaksi sandbox end-to-end; `kubectl diff` kosong.

### K-5 · Panel 3Pay — LB + env Cloud Run (project `tokobuah-production`)

- **Owner**: DevOps
- **Repo/Path**: LB `panel-3pay-prod-ip` (34.111.236.193), URL map + cert LB; repo FE `3pay-panel`
  (branch `main-merchant`/`main-superadmin`/`main-reseller`) — branding Tri-Pays sudah masuk `v1.0.1`
- **Aksi**:
  1. Tambah cert managed/origin untuk `app`/`admin`/`agent.tri-pays.com` di URL map (host rule baru,
     tanpa menghapus rule `vapay.site` di tahap 1).
  2. Tahap 2: update env Cloud Run `fe-3pay-merchant`, `fe-3pay-superadmin`, `fe-3pay-reseller`:
     hostname (`REQUEST_HOSTNAME`/`PGA_HOSTNAME`/semua env yang berisi `vapay.site`) → `*.tri-pays.com`
     via `--update-env-vars`. **LARANG `--set-*`** (global §10: REPLACE seluruh map env).
     Header `x-hostname` yang dikirim BFF ke wl-be ikut berubah → `app.tri-pays.com`
     (subdomain di luar `app`/`loader`/`iframe`/`docs` ditolak "Wrong Domain").
  3. `BE_UPSTREAM=http://10.20.16.66` **tidak berubah** (ILB bebas domain).
- **Verifikasi**: 3 panel 200 via Cloudflare; login + TOTP jalan; akses langsung IP LB → 403.

### K-6 · Backoffice vendor `tripay-fe` (`poweronepay.*`)

- **Owner**: DevOps
- **Repo/Path**: LB global 8.232.49.38, cert `tripay-fe-cert`, Cloud Armor `tripay-fe-vpn-allowlist`,
  IAP client; DNS record DNS-only di zone
- **Aksi**: kalau ikut rebrand → record `poweronepay.tri-pays.com` (DNS-only), cert GLB baru,
  IAP domain gate diupdate. Boleh menyusul (internal-only, tidak memblokir cutover).
- **Verifikasi**: dari IP VPN → 302 login Google; dari luar → 403.

### K-7 · Monitoring & alert (sebagai kode)

- **Owner**: DevOps
- **Repo/Path**: `company-deployment-key/production/tripay/monitoring/`
  (`uptime-api.json`, `uptime-open.json`, `uptime-cb.json`, `alert-endpoint-down.json` + `apply.py`)
- **Aksi**: ganti host `*.vapay.site` → `*.tri-pays.com` di file JSON, `python3 apply.py --apply`
  (jangan ubah lewat Console — itu drift).
- **Verifikasi**: uptime check hijau 3 region; `python3 apply.py` (mode cek) tanpa diff.

### K-8 · Kartu klaim `infra-stuff`

- **Owner**: DevOps (room-Mac)
- **Repo/Path**: `~/tokobuah/infra-stuff/claims/surface/` — 7 kartu: `tripay-prod-{api,open}-public-live`,
  `tripay-prod-cb-*` (cek nama persis), `3pay-{app,admin,agent}-*-live`, `tripay-fe-prod-live`;
  + kartu security yang menyebut hostname (`tripay-be-staging-hostname-guard` dll. dicek satu per satu)
- **Aksi**: Tahap 1 — tambah kartu `*-tri-pays-live` baru (paralel dengan kartu vapay).
  Tahap 2 — flip/retire kartu `vapay` setelah cutover + redirect 301 aktif. `git pull` dulu, edit
  kartu yang ada (jangan duplikat), commit.
- **Verifikasi**: engine sweep berikutnya hijau; `status-brief.md` regenerasi menunjukkan domain baru.

### K-9 · Pihak eksternal

| Pihak | Yang perlu diubah | Pemilik |
| --- | --- | --- |
| **Provider FPR & EXCM** | URL callback terdaftar → `https://cb.tri-pays.com/v1/trx/excm`, `/v1/wd/excm` (path per provider) | Owner + DevOps (koordinasi provider). IP whitelist kami di sisi mereka **tidak berubah** (34.126.148.104 / 34.124.192.178) |
| **Engine `backend-pg`** (repo `backend-pg`, project `tokobuah-production`) | Base URL merchant-nya ke `open.tri-pays.com` + header `hostname: open.tri-pays.com` | Developer backend-pg. Whitelist IP NAT dua arah tetap sama |
| **Merchant eksternal** (saat sudah ada) | Base URL API open + docs | Owner (pengumuman) |
| **Semua user passkey** | Re-register passkey (rpID terikat `app.<domain>`) | Owner (pengumuman; saat ini belum ada passkey production → gratis) |

### K-10 · Domain lama `vapay.site` (masa overlap)

- **Owner**: owner
- **Repo/Path**: zone `vapay.site` (Cloudflare), registrar Namecheap (expired 2027-11-30)
- **Aksi**: selama overlap, record tetap menunjuk infrastruktur yang sama (dual-host di K-3/K-5).
  Setelah cutover stabil: ubah jadi **redirect 301 permanen** ke `tri-pays.com` (min. sampai
  expire), jangan matikan mendadak — transaksi pending & bookmark masih menembak domain lama.
- **Verifikasi**: `curl -I https://api.vapay.site/healthz` tetap 200 selama overlap;
  setelah redirect: 301 → domain baru.

---

## Checklist cutover (Tahap 2, saat aba-aba owner)

1. [ ] K-4 flip `HOST` + rolling restart — **pemicu cutover**
2. [ ] K-5 env Cloud Run (`--update-env-vars`) + hapus host rule `vapay.site` di URL map panel
3. [ ] K-7 monitoring flip
4. [ ] Verifikasi: `/healthz` semua host 200; login panel + TOTP; transaksi sandbox end-to-end;
      callback sandbox dari provider masuk; `kubectl diff` kosong
5. [ ] K-8 kartu flip/retire + commit
6. [ ] K-9 notifikasi provider & backend-pg (kalau belum)
7. [ ] K-10 redirect 301 `vapay.site` (beberapa hari kemudian)

Urutan Tahap 1 (pre-stage): K-1 → K-2 → K-3 → K-5(hanya host rule & cert) → verifikasi
`*.tri-pays.com/healthz` 200 paralel — tanpa menyentuh `vapay.site` sama sekali.

## Fakta terkait (kartu `claims/` yang menyebut domain lama)

Dibuat/diverifikasi 2026-12-01: `tripay-prod-api-public-live`, `tripay-prod-open-public-live`,
`tripay-fe-prod-live`, `3pay-app-vapay-live`, `3pay-admin-vapay-live`, `3pay-agent-vapay-live`,
+ uptime check GCP ×3. Semua mengikuti K-8 saat cutover.
