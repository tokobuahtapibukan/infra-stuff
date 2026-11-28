# Rencana: Isolasi Kredensial DB Antar-Tenant (Staging)

Status: **IN PROGRESS — langkah 1–2 selesai; langkah 3 ditunda atas keputusan user
(2026-11-28)**. Menunggu persetujuan per-aksi (§3) untuk melanjutkan.
Lingkup: tenant staging `ikndev` (ns `client`) & `ikndemo` (ns `ikndemo`) pada
Cloud SQL `staging-postgresql` (10.59.128.3).

## Progress (2026-11-28)

| # | Status | Catatan |
| :-- | :-- | :-- |
| 1 | ✅ | Backup on-demand sukses |
| 2 | ✅ | `ikndev_rw` & `ikndemo_rw` dibuat (password sesuai kebijakan Cloud SQL: lower+upper+digit+non-alnum; `_` lolos, gunakan `_` — charset `!@#$%^&*` via `openssl base64` bisa kosong). Password acak disimpan ke K8s Secret `db-user-ikndev` (ns `client`) & `db-user-ikndemo` (ns `ikndemo`); verified login langsung: `ikndev_rw@backend_db`, `ikndemo_rw@ikndemo_backend` |
| 3 | ⏸️ | **Ditunda user 2026-11-28.** Draft SQL GRANT/REVOKE tersedia di §7 |
| 4–8 | ⏳ | Belum |
| 9 | ⏳ | Belum |

Juga: user uji `_pwdtest_rw` / `_symu_rw` (diagnosa kebijakan) sudah dihapus dengan
izin eksplisit user (§2).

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

Verifikasi pasca-grant (read-only): login tiap user → `SELECT count(*)` di DB
sendiri OK; koneksi ke DB lain ditolak (`permission denied for database`).
