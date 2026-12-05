# Peta Label Billing per Service (Cost Attribution)

> Tujuan: satu-satunya rujukan mapping **service ↔ label billing ↔ repo ↔ database**.
> Dibuat dari sesi verifikasi 2026-12-05 (BigQuery billing export + konsol GCP, read-only)
> dan konfirmasi owner (user) pada tanggal yang sama.

## Sumber data biaya

- **BigQuery billing export**: `tokobuah-staging-499001.billing_export.gcp_billing_export_v1_0159BB_6C4C6D_7AA974`
  (standard v1 export, billing account `0159BB-6C4C6D-7AA974`, data mulai 2026-08-30).
- **Label standar yang disepakati**: `cost-center=<kategori>` — kategori saat ini:
  `partner-data`, `payment-gateway`, `fruit4d`.
- Contoh yang sudah benar: partner-data (label `cost-center=partner-data`, `service=mysql-analytics`,
  `project=partner-analytics`, `environment=staging`) → Nov 2026 USD 237,98, ter-atribusi penuh.

## Kategori: `payment-gateway` (Tripay / 3pay)

| Komponen | Tipe resource | Project | Label cost-center? |
|---|---|---|---|
| Repo `tripay-sc` (backend/sc) | kode → Cloud Run/K8s | staging & production | ❌ belum |
| Repo `tripay-fe` | Cloud Run `tripay-fe`, `fe-3pay-merchant`, `fe-3pay-reseller`, `fe-3pay-superadmin` | staging & production | ❌ belum |
| Repo `3pay-panel` | kode → layanan 3pay | staging & production | ❌ belum |
| MongoDB Atlas (pay-as-you-go) | Marketplace project `pr-334eb99aa9ffb192` — **sepenuhnya milik payment gateway** | billing account sama | n/a (project khusus) |
| Biaya ter-atribusi Nov 2026 | GKE namespace allocation: `staging-gke-standard` USD 5,78 + `prod-core-cluster` USD 1,36; MongoDB Atlas USD 88,15 | | sebagian |

> Catatan: MongoDB Atlas Nov 2026 = USD 88,15 (gross) — karena lewat project marketplace khusus,
> angka ini bisa langsung diatribusikan ke payment gateway tanpa label tambahan.

## Kategori: `fruit4d`

| Komponen | Tipe resource | Project | Label cost-center? |
|---|---|---|---|
| Repo `fruit-lottery` | kode (front/FE) | staging | ❌ belum |
| Repo `api-fruit-lottery` | kode (API) | staging | ❌ belum |
| VM `prod-fruit4d-ingress` | e2-micro, `asia-southeast1-b`, dibuat **2026-11-29** | production | ❌ belum |
| Cloud SQL `prod-fruit4d-mysql` | MySQL 8.4, db-custom-1-3840, ZONAL — **database summon-an sendiri** | production | ❌ belum |
| Cloud SQL `prod-fruit4d-mysql-replica-1` | replica dari di atas → biaya instance ganda | production | ❌ belum |
| GKE namespace `fruit4d` | alokasi node | `staging-gke-standard` | ✅ terbaca via k8s-namespace |
| Biaya ter-atribusi Nov 2026 | USD 4,89 (GKE node share saja) | | sebagian |

## Kategori: `partner-data`

- Sudah berlabel lengkap (`cost-center=partner-data` dll.) — Nov 2026 USD 237,98 (staging, mysql-analytics).

## Angka bulanan yang sudah diverifikasi (Nov 2026)

| Bulan | Gross | Kredit | Net |
|---|---|---|---|
| Sep 2026 | 6.494,46 | -236,97 | 6.257,49 |
| Okt 2026 | 7.564,79 | -318,96 | 7.245,83 |
| Nov 2026 | 7.267,07 | -340,50 | **6.926,57** |

Total Nov selaras dengan screenshot billing console: USD 6.933,70 (selisih pembulatan).

## Konsekuensi label belum lengkap

Biaya Cloud Run (fe-3pay-*/tripay-fe/fruit-lottery), VM ingress fruit4d, Cloud SQL fruit4d,
dan LB domain 3pay/fruit4d saat ini **nyampur di bucket bersama** (Networking USD 808,28;
Cloud Run USD 246,80; Cloud SQL USD 1.690,36 per Nov). Tindakan:

1. Pasang label `cost-center=payment-gateway` / `cost-center=fruit4d` pada resource di tabel di atas
   (Cloud Run: `--update-labels` atau gcloud run deploy dengan label; Cloud SQL & VM: label resource;
   LB: label forwarding rule + backend service).
2. Kartu fix-tracking `billing-label-cost-center-coverage` di `claims/` menjaga agar begitu
   terpasang, drift engine mendeteksi kemunculannya di billing export.
3. Mulai Desember, laporan cost per service bisa memakai `cost-center` penuh.
