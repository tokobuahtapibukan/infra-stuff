# Runbook: Redis (Memorystore) Maintenance & Data Protection

> Terakhir diupdate: 2026-12-04. Sumber: notifikasi resmi Google (email GCP, 3 Des 2026)
> + verifikasi live via `gcloud redis instances describe`.

## 1. Konteks

- Google Cloud menjadwalkan **maintenance wajib Memorystore** fleet-wide antara
  **5 Des 2026, 1:00 AM PST – 18 Des 2026, 11:59 PM PST**.
- Tidak bisa ditunda, tidak ada notifikasi ulang sebelum eksekusi.
- Tanpa window, Google mengeksekusi kapan pun — termasuk jam sibuk.

## 2. Konfigurasi terkini (diset 4 Des 2026)

> **UPDATE 5 Des 2026**: maintenance wajib Google sudah DILEWATI via self-service —
> semua 9 instance di-apply manual ke versi `20261124_00_00` (READY terverifikasi,
> whitelist terisi pasca-restart: companies 15, shadow 6, per-company set utuh =
> bukti RDB recovery bekerja). Window Sabtu 02:00 WIB tetap aktif untuk maintenance
> Google berikutnya. Backup fresh: `backups/redis-whitelist-prod-20261205.json`.

**Semua instance** (prod ×7 + staging ×2) memakai window:

| | Nilai |
|---|---|
| Day (UTC) | `FRIDAY` |
| Start | `19:00 UTC` |
| Lokal | **Sabtu 02:00–03:00 WIB** |
| Durasi | 1 jam |
| Periode maintenance Google | 5–18 Des → window efektif pertama: **Sabtu 12 Des 02:00 WIB** |

| Instance | Project | Tier | Persistensi |
|---|---|---|---|
| prod-ipwhitelist-redis | tokobuah-production | BASIC | **RDB 1h** (4 Des) |
| prod-auth-redis | tokobuah-production | BASIC | **RDB 1h** (4 Des) |
| prod-game-queue-redis | tokobuah-production | BASIC | RDB 1h (sudah ada) |
| prod-shared-redis, prod-game-redis, prod-pga-redis, prod-fruit4d-redis | tokobuah-production | BASIC | DISABLED (cache-only, regenerable) |
| staging-redis | tokobuah-staging-499001 | BASIC | RDB 1h (sudah ada) |
| game-redis | tokobuah-staging-499001 | BASIC | DISABLED |

Command yang dipakai (untuk referensi/instance baru):
```
gcloud redis instances update <NAME> --project=<PROJECT> --region=asia-southeast1 \
  --maintenance-window-day=FRIDAY --maintenance-window-hour=19
gcloud redis instances update <NAME> --project=<PROJECT> --region=asia-southeast1 \
  --persistence-mode=RDB --rdb-snapshot-period=1h
```
Catatan: `--maintenance-policy` **bukan** flag yang valid di gcloud versi sekarang —
set `--maintenance-window-day/hour` otomatis menjadikan policy weekly.

## 3. Pemakai per instance (blast radius)

| Instance | Pemakai | Data | Risiko saat restart |
|---|---|---|---|
| prod-ipwhitelist-redis | whitelist-engine (ns core, `/check` dipanggil gamelist-engine & domain-management) | **IP whitelist per-company + shadow** (persisten) | dengan RDB 1h: pulih otomatis dari snapshot; sisa risiko ≤1 jam perubahan. Saat kosong: engine **fail-open** (semua IP diizinkan) — tidak ada panel terkunci |
| prod-auth-redis | auth-engine + 14+ client tenant | session/cache | user login ulang |
| prod-game-queue-redis | client tenant (BullMQ) | antrian job | job sejak snapshot terakhir → retry BullMQ |
| prod-game-redis | game-engine | cache/state | refill otomatis |
| prod-pga-redis | backend-pg | cache | refill otomatis |
| prod-fruit4d-redis | fruit4d (scheduler, integrator, seamless, consumer, BO) | cache/state | refill; scheduler pull ulang |
| staging-redis, game-redis | staging | cache | ringan |

**Tripay payment gateway tidak memakai Redis — money-flow tidak terdampak.**

## 4. Perilaku whitelist-engine saat Redis bermasalah (dari kode `whitelist-engine-go`)

- Redis **error** (reboot 1–3 menit): lapisan `CachedWhitelistRepository` (controller,
  `CHECK_CACHE_TTL_SECONDS`, default 5s) bertindak *stale-while-error* — `/check`
  tetap menjawab dengan data terakhir. Tidak ada error ke pemanggil selama cache ada.
- Redis **hidup tapi kosong**: `len(ips)==0 → Allow(true)` — whitelist jadi no-op
  **senyap** (fail-open, by design untuk company yang belum di-seed) sampai di-restore.
- Repo repo-layer tidak menyentuh disk; satu-satunya salinan data = Redis (+ snapshot RDB
  + backup export JSON).

## 5. Backup & restore whitelist

- Backup manual terakhir: `backups/redis-whitelist-prod-20261204.json`
  (15 key, 168 member; format: `{source, exported_at, keys: {<key>: {type: set, ttl: -1, members: [...]}}}`).
  Riwayat: 2026-11-26 (14 key — sebelum tenant kinsa1001).
- **Refresh backup sebelum window pertama (12 Des)** — export ulang, simpan dengan tanggal baru.
- Restore (jalankan dari pod yang bisa reach `10.60.130.219:6379`):
  ```bash
  # contoh: pod redis-cli sementara di ns core
  kubectl -n core run redis-cli-tmp --rm -it --image=redis:7 -- bash
  # lalu per set:
  redis-cli -h 10.60.130.219 SADD whitelist:companies <code...>
  redis-cli -h 10.60.130.219 SADD whitelist:company:<code> <ip...>
  redis-cli -h 10.60.130.219 SADD whitelist:shadow <ip...>
  # verifikasi:
  redis-cli -h 10.60.130.219 SCARD whitelist:companies   # expect 12
  ```
- Snapshot RDB **tidak** bisa dipakai untuk restore manual (hanya recovery internal
  instance) — makanya backup JSON tetap wajib.

## 6. Checklist pre-window (Jumat malam / Sabtu 02:00 WIB, pertama: 12 Des)

- [ ] Depth queue BullMQ rendah (`prod-game-queue-redis`)
- [ ] Snapshot RDB terakhir < 1 jam (`gcloud redis instances describe ... persistenceConfig`)
- [ ] Backup JSON whitelist fresh tersedia
- [ ] Tidak ada deploy terjadwal lain di window yang sama

## 7. Checklist post-window (Sabtu pagi)

- [ ] Semua instance `READY` (`gcloud redis instances list`)
- [ ] Whitelist terisi: `SCARD whitelist:companies` = 12, per-company set tidak kosong
- [ ] Alert monitoring nol (16 policy tripay/prod aktif)
- [ ] Login-flow normal (auth-engine)

## 8. Owner

- Infra (kartu ini & konfigurasi): infra-stuff room
- whitelist-engine: repo `whitelist-engine-go` (devops)
- game-engine / fruit4d: ns game
- auth-engine & client tenants: ns core
