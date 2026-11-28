# Rencana: Isolasi Kredensial DB Antar-Tenant (Staging)

Status: **SELESAI untuk tenant ikndev/ikndemo (langkah 1–7 + 6b). Langkah 8 (rotasi
superuser) DITUNDA — blast radius lintas-service (lihat §8).**

## Progress (2026-11-29)

| # | Status | Catatan |
| :-- | :-- | :-- |
| 1 | ✅ | Backup on-demand sukses |
| 2 | ✅ | `ikndev_rw` & `ikndemo_rw` dibuat (password sesuai kebijakan Cloud SQL; gunakan `_` utk non-alnum — charset `!@#$%^&*` via openssl base64 bisa kosong). Password acak di K8s Secret `db-user-ikndev` (ns `client`) & `db-user-ikndemo` (ns `ikndemo`); verified login `ikndev_rw@backend_db`, `ikndemo_rw@ikndemo_backend` |
| 3 | ✅ | Grant (CONNECT/TEMP + USAGE/CREATE schema public + ALL tables/sequences/functions + default privileges) + REVOKE CONNECT dari role (tidak efektif utk CONNECT — lihat catatan verifikasi §7) |
| 4 | ✅ | Isolasi data terverifikasi: SELECT di DB sendiri OK; SELECT tabel di DB tenant lain = `permission denied`. User memilih **opsi A** (cukup isolasi data; CONNECT lintas-DB default PG tetap terbuka — keputusan eksplisit user 2026-11-29) |
| 5 | ✅ | pgbouncer switch: ConfigMap jadi template `__DB_PASSWORD__`, Deployment + initContainer `render-pgbouncer-ini` (busybox, sed dari Secret `db-user-*`) — pgbouncer connect upstream sebagai `ikndev_rw`/`ikndemo_rw` (verified `current_user`). Password postgres tidak lagi di ConfigMap/repo |
| 6 | ✅ | `BACKEND_DB_URL` live di-patch ke per-tenant user (repo ikndemo pakai placeholder, §5) |
| 6b | ✅ | **Temuan saat verifikasi**: `MIGRATION_DB_URL` & `REPORT_DIRECT_DB_URL` ada di **ConfigMap** (bukan secret) memakai `postgres` superuser + DSN berisi password postgres plaintext di repo → dipindah ke Secret `db-user-*/direct_dsn` (env override di deployment); key dihapus dari configmap repo+live. Memperbaiki kelalaian enumerasi awal (hanya cek secret) — §8 |
| 7 | ✅ | Verifikasi: migrasi startup sukses sebagai tenant user (`using separate connection... migrations completed successfully`); koneksi `postgres` dari pod tenant = 0; pods Running |
| 8 | ⏸️ | **DITUNDA** — lihat §8 |
| 9 | ⏳ | Dokumen ini + commit (pushed menunggu konfirmasi) |

Juga: user uji `_pwdtest_rw` / `_symu_rw` dihapus dengan izin eksplisit user (§2).
⚠️ Password postgres pernah terekspos plaintext di chat sesi ini (2×) → rotasi superuser
tetap direkomendasikan (langkah 8).

## 1. Temuan (diverifikasi live 2026-11-28, read-only)

| Fakta | Detail |
| :-- | :-- |
| Instance | Cloud SQL `staging-postgresql` (POSTGRES_18, private IP `10.59.128.3`) |
| User DB yang ada | hanya `postgres` (BUILT_IN, superuser) + `cloudsqladmin` (internal GCP) |
| Koneksi runtime `ikndev` | pod → pgbouncer `client` (:6432) → `backend_db` — `current_user = postgres` |
| Koneksi runtime `ikndemo` | pod → pgbouncer `ikndemo` (:6432) → `ikndemo_backend` — `current_user = postgres` |
| `BACKEND_DB_URL` (secret) | `postgres://postgres:********@new-backend-pgbouncer:6432/{backend_db\|ikndemo_backend}?sslmode=disable` — user **postgres** di kedua tenant |
| pgbouncer.ini | password DB **plaintext di ConfigMap** (`user=postgres password=...`), ikut repo, di kedua tenant |
| Jobs/CronJobs migrasi | tidak ada di kedua namespace |
| `MIGRATION_DB_URL` / `REPORT_DIRECT_DB_URL` | tidak ada di secret kedua tenant |

**Masalah:** isolasi saat ini hanya pemilihan DSN (nama database), tanpa enforcement.
Kedua tenant login sebagai superuser `postgres` dengan password identik yang juga
tersimpan plaintext di ConfigMap. Satu kebocoran membuka dua tenant + semua DB
di instance (10 database, termasuk `audit_db`, `ikn_shared_db`, `pga`).
Tidak ada accountability/least-privilege antar-tenant.

## 2. Desain target

- User DB non-superuser per tenant, **LOGIN** dengan password acak (disimpan di
  K8s Secret terpisah, tidak pernah plaintext di repo/ConfigMap/chat):
  - `ikndev_rw` → database `backend_db`
  - `ikndemo_rw` → database `ikndemo_backend`
- Privilege: CONNECT hanya ke DB miliknya; USAGE+CREATE di schema `public`;
  SELECT/INSERT/UPDATE/DELETE + sequence di objek yang ada; ALTER DEFAULT
  PRIVILEGES untuk objek baru (agar migrasi DDL masa depan jalan sebagai user ini).
- `REVOKE CONNECT ON DATABASE` setiap DB lain (enumerasi semua database live)
  dari masing-masing role — enforce isolasi sekaligus menghalangi koneksi nyasar.
- Runtime beralih ke user tenant: pgbouncer.ini (`[databases]` user) + `BACKEND_DB_URL`.
- Password pgbouncer dipindah dari ConfigMap → K8s Secret + render saat start
  (initContainer), menghapus plaintext dari repo.
- Password superuser `postgres` di-rotasi di **langkah terakhir**, setelah tidak
  ada lagi koneksi runtime superuser (kecuali maintenance manual).

## 3. Urutan aksi (semua staging; persetujuan per-aksi wajib — §3)

| # | Aksi | Perintah (ringkas) | Mutasi? | Izin |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Backup on-demand instance (safety net rollback) | `gcloud sql backups create --instance=staging-postgresql` | ✅ | butuh |
| 2 | Buat user `ikndev_rw` & `ikndemo_rw` (+ K8s Secret `db-user-{tenant}`) | `gcloud sql users create ... --password=<acak>` + `kubectl create secret` | ✅ | butuh |
| 3 | Grant/revoke privilege per tenant (via psql superuser, read dari pod) | SQL `GRANT/ALTER DEFAULT PRIVILEGES/REVOKE CONNECT` | ✅ | butuh |
| 4 | Verifikasi akses antar-tenant (psql read-only) | `connect ke DB lain → harus ditolak` | ❌ | — |
| 5 | Switch pgbouncer per tenant (user + password dari Secret, render ini) | edit ConfigMap+Secret+Deployment (initContainer) + `kubectl apply` + rollout | ✅ | butuh |
| 6 | Update `BACKEND_DB_URL` di secret per tenant | `kubectl edit secret` (nilai user baru) | ✅ | butuh |
| 7 | Verifikasi end-to-end | `current_user` di pgbouncer = tenant user; `/livez`; `pg_stat_activity` tanpa `postgres` | ❌ | — |
| 8 | Rotasi password superuser `postgres` | `gcloud sql users set-password --user=postgres` | ✅ | butuh |
| 9 | Dokumentasi + commit + kartu claim | `docs/` + `claims/` | — | — |

## 4. Rollback

- Korupsi/error parah → restore backup on-demand (langkah 1).
- Runtime gagal → revert pgbouncer.ini + ConfigMap lama (`kubectl apply` versi
  sebelumnya + rollout) dan kembalikan `BACKEND_DB_URL`.
- User DB baru bersifat non-destruktif; dihapus hanya setelah dipastikan tidak
  dipakai dan dengan izin eksplisit (§2).

## 5. Risiko / blast radius

- Staging saja (2 tenant dari instance yang juga menampung DB lain — DB lain
  tidak tersentuh kecuali rotasi superuser di langkah 8).
- Downtime runtime singkat (~detik—<1 mnt, connection reset) saat rollout pgbouncer.
- Grant kurang lengkap (sequence/trigger) → error runtime; dimitigasi verifikasi
  menyeluruh sebelum switch (langkah 4).
- Rotasi `postgres` memengaruhi SEMUA koneksi yang masih superuser → hanya
  dijalankan setelah verifikasi tidak ada koneksi runtime `postgres` tersisa.

## 6. Open item (verifikasi read-only sebelum eksekusi — Phase 0)

- [ ] Enumerasi 10 database live + owner (daftar presisi `REVOKE CONNECT`).
- [ ] Siapa menjalankan DDL/migrasi per tenant saat ini (seed_bootstrap / admin
      manual)? memastikan `ikndev_rw`/`ikndemo_rw` punya CREATE cukup.
- [ ] Konfirmasi tidak ada layanan/tooling lain (drift engine, dashboard, script
      admin) yang login sebagai `postgres` runtime.

## 7. Draft SQL langkah 3 (GRANT/REVOKE — belum dieksekusi; tunggu persetujuan)

12 database live di instance: `audit_db`, `backend_db`, `cloudsqladmin`,
`connector_summary`, `domain_management`, `gamelist`, `ikn_shared_db`,
`ikndemo_backend`, `pga`, `postgres`, `spinwheel`, `superadmin_reports`.
(`cloudsqladmin` milik GCP, disisakan.)

```sql
-- ikndev_rw -> backend_db
GRANT CONNECT, TEMPORARY ON DATABASE backend_db TO ikndev_rw;
GRANT USAGE, CREATE ON SCHEMA public TO ikndev_rw;
GRANT ALL PRIVILEGES ON ALL TABLES    IN SCHEMA public TO ikndev_rw;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO ikndev_rw;
GRANT ALL PRIVILEGES ON ALL FUNCTIONS IN SCHEMA public TO ikndev_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
  GRANT ALL PRIVILEGES ON TABLES TO ikndev_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
  GRANT ALL PRIVILEGES ON SEQUENCES TO ikndev_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
  GRANT ALL PRIVILEGES ON FUNCTIONS TO ikndev_rw;
REVOKE CONNECT ON DATABASE audit_db, connector_summary, domain_management,
  gamelist, ikn_shared_db, ikndemo_backend, pga, postgres, spinwheel,
  superadmin_reports FROM ikndev_rw;

-- ikndemo_rw -> ikndemo_backend (pola sama)
GRANT CONNECT, TEMPORARY ON DATABASE ikndemo_backend TO ikndemo_rw;
GRANT USAGE, CREATE ON SCHEMA public TO ikndemo_rw;
GRANT ALL PRIVILEGES ON ALL TABLES    IN SCHEMA public TO ikndemo_rw;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO ikndemo_rw;
GRANT ALL PRIVILEGES ON ALL FUNCTIONS IN SCHEMA public TO ikndemo_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
  GRANT ALL PRIVILEGES ON TABLES TO ikndemo_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
  GRANT ALL PRIVILEGES ON SEQUENCES TO ikndemo_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
  GRANT ALL PRIVILEGES ON FUNCTIONS TO ikndemo_rw;
REVOKE CONNECT ON DATABASE audit_db, backend_db, connector_summary,
  domain_management, gamelist, ikn_shared_db, pga, postgres, spinwheel,
  superadmin_reports FROM ikndemo_rw;
```

## 8. Langkah 8 (rotasi password `postgres`) — DITUNDA dengan data blast radius

Enumerasi live (2026-11-29) pemakaian `postgres` di `staging-postgresql`
(10.59.128.3) — **masih banyak service di luar tenant yang login superuser**:

| client_addr | DB | Kemungkinan sumber |
| :-- | :-- | :-- |
| `34.2.153.31` (7 sesi) | backend_db, pga | workstation dev **DBeaver** |
| `10.248.0.52` (6) | audit_db | audit-engine (core ns) |
| `10.248.0.101` (6) | gamelist | gamelist-engine |
| `10.248.1.22` (6) | spinwheel | spinwheel-engine |
| `10.248.0.76` (3) | pga | service pga |
| `10.248.0.62` (1) | domain_management | domain-management |
| `10.248.0.34` (1) | connector_summary | connector-summary |
| `10.248.0.83` (1) | ikn_shared_db | ikn-shared consumer |

**Konsekuensi**: rotasi password `postgres` akan memutus SEMUA sesi di atas sampai
masing-masing service dimigrasi ke user per-service. Bukan operasi tenant-satu —
**butuh koordinasi tim** (§7). Rekomendasi: mulai sebagai proyek migrasi bertahap
(per service: audit-engine, gamelist, spinwheel, pga, domain-management,
connector-summary, ikn-shared) dengan pola yang sama seperti tenant (Secret + user
spesifik + GRANT terbatas), lalu rotasi di akhir. Untuk sementara tenant sudah aman
karena runtime tenant sama sekali tidak lagi memakai `postgres`.

Verifikasi pasca-grant (read-only) 2026-11-28:
- ✅ Isolasi DATA efektif: `ikndemo_rw` SELECT tabel di `backend_db` → `permission denied
  for table`; `ikndev_rw` SELECT tabel di `ikndemo_backend` → ditolak. `has_table_privilege`
  di DB sendiri `t`, di DB lain `f`.
- ⚠️ Isolasi KONEKSI (CONNECT) **tidak tercapai** lewat `REVOKE ... FROM <role>` saja:
  `CONNECT` di-grant default ke `PUBLIC` untuk semua database, jadi role yang di-revoke
  tetap dapat CONNECT via PUBLIC (terverifikasi: `has_database_privilege = true` dan login
  lintas-DB berhasil). Enforcement data tetap solid, tapi DSN keliru tidak "ditolak di
  gerbang" — baru gagal saat query.
- Opsi untuk isolasi level koneksi yang benar: `REVOKE CONNECT ON DATABASE backend_db /
  ikndemo_backend FROM PUBLIC` lalu GRANT ulang ke role tenant (sudah di-grant).
  Blast radius: hanya login non-superuser ke 2 DB tenant (terverifikasi tidak ada
  konektor non-superuser lain di kedua DB itu; pgbouncer/admin via `postgres` superuser
  tidak terpengaruh). **Keputusan user menunggu**.
