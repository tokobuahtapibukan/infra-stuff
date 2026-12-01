# Fruit4d Secrets — Rumus Derivation (peta wajib-baca sebelum deploy/rotate secret fruit4d)

> Lahir dari sesi rotasi 2026-11-29/30 (api-fruit-lottery): secret snapshot yang dikirim
> developer ternyata **basi** (isi nilai lama yang sudah ditolak), dan `FRUIT4D_WALLET_SECRET`
> yang ter-deploy ternyata **salah sejak awal** (terisi master key, bukan wallet secret).

## Rumus derivation (dari developer, terverifikasi live dari DB prod)

Master key: `WALLET_SECRET_KEY` (AES-256-GCM key di configmap/secret game-engine prod) —
ini kunci yang dipakai `encryptSecret/decryptSecret` (`src/domain/shared/crypto.ts`).

| K8s secret / env | Nilai yang benar = |
| :-- | :-- |
| `FRUIT4D_API_KEY` (game-engine, game ns) | `decrypt(companies.api_key_enc)` — kolom DB `companies` |
| `SEAMLESS_API_KEY` (fruit4d ns) | `decrypt(companies.api_key_enc)` — nilai sama dengan di atas (pasangan kunci) |
| `FRUIT4D_WALLET_SECRET` (game-engine) | `decrypt(companies.wallet_secret_enc)` — **plaintext**, bukan ter-encrypt, bukan master key |

Cara verifikasi hash (tanpa menampilkan nilai — §5): bandingkan `sha256(k8s secret)` vs
`sha256(decrypt(kolom _enc))` — harus sama. Query DB via pod MySQL, jangan lewat log.

## Aturan rotate

- `FRUIT4D_API_KEY` / `SEAMLESS_API_KEY`: boleh di-rotate **berpasangan** — generate kunci
  baru → encrypt dengan `WALLET_SECRET_KEY` → update kolom `companies.api_key_enc` →
  patch kedua k8s secret → restart pod terkait. Probe: kunci baru diterima (HTTP 400 di
  level validasi), kunci lama ditolak 401.
- `FRUIT4D_WALLET_SECRET`: patch ulang dari `decrypt(companies.wallet_secret_enc)`.
- ⛔ **`WALLET_SECRET_KEY` (master key) JANGAN di-rotate** tanpa migrasi re-enkripsi seluruh
  kolom `_enc` di DB — kalau diganti mentah, SEMUA nilai ter-enkripsi tidak bisa didekripsi lagi.

## Gotcha operasional

1. **Snapshot secret dari developer ≠ sumber kebenaran.** Snapshot bisa basi (nilai lama).
   Sumber kebenaran = DB `companies` + rumus di atas. Deploy manual selalu derive dari DB.
2. Rotasi hanya berlaku untuk SATU aksi/target — izin untuk rotate secret A bukan izin untuk
   secret B (§0.2), dan tiap rotate diakhiri probe dua arah (baru diterima, lama ditolak).
3. Backup secret pre-rotation taruh di folder temp dengan `chmod 600`, bukan di repo (§5).
