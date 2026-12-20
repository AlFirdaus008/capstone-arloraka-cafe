# Arloraka Coffee anomaly scoring API

## Problem Statement

Arloraka Coffee menerima laporan penjualan dari banyak freelancer yang berjualan di berbagai lokasi, misalnya area kampus, area perkantoran, Car Free Day, acara organisasi atau komunitas, dan penjualan langsung. Setiap laporan memuat waktu penjualan, freelancer, lokasi, dan jumlah botol yang terjual. Pemilik (owner) meninjau laporan tersebut dalam proses verifikasi yang terpisah dari layanan ini.

Masalah yang ingin diselesaikan:

- **Peninjauan manual tidak efisien.** Memeriksa setiap laporan satu per satu memakan waktu dan membuat laporan yang benar-benar janggal mudah terlewat ketika volume laporan bertambah.
- **Satu aturan tunggal tidak cukup.** Jumlah botol yang wajar di Car Free Day berbeda dari area perkantoran. Angka yang biasa bagi satu freelancer bisa janggal bagi freelancer lain. Penjualan di lokasi yang belum pernah atau jarang dikunjungi seorang freelancer juga perlu diperhatikan, walaupun jumlah botolnya tampak normal.
- **Label tidak tersedia saat laporan masuk.** Status "janggal" baru diketahui setelah owner memeriksa, sehingga model harus mampu menilai laporan baru tanpa bergantung pada label.

Tujuan proyek:

1. Memberi setiap laporan skor kejanggalan beserta alasan yang bisa dibaca owner.
2. Menandai laporan yang perlu ditinjau (`is_anomaly`) dengan tiga kode alasan: `ISOLATION_FOREST_ANOMALY`, `NEW_LOCATION_FOR_FREELANCER`, dan `RARE_LOCATION_FOR_FREELANCER`.
3. Menjaga beban notifikasi tetap kecil: batas 12% transaksi saat memilih ambang pembanding, dan false alarm sesedikit mungkin.
4. Menyediakan layanan REST API (FastAPI) yang dapat dipanggil backend aplikasi.

Metrik keberhasilan: Precision, Recall, F1, False Positive Rate (FPR), dan Average Precision (AP) pada set test kronologis. Recall diprioritaskan selama rasio notifikasi tetap rendah.

Di luar cakupan: keputusan akhir tetap pada owner. Model hanya memprioritaskan laporan yang perlu ditinjau dan tidak menolak atau menyetujui laporan secara otomatis.

## Project Overview

Proyek ini adalah pipeline deteksi anomali untuk laporan penjualan freelancer. Model dilatih tanpa label (unsupervised) pada data historis. Label `is_anomaly` hanya dipakai untuk memilih parameter dan mengevaluasi hasil. Keputusan akhir digabung dari dua sumber: skor model Isolation Forest dan aturan riwayat lokasi freelancer.

**Alur kerja**

```text
sales_master_5750.csv
  -> validasi data dan konversi zona waktu (WIB -> UTC)
  -> riwayat freelancer (hanya transaksi dengan timestamp lebih awal)
  -> split kronologis 70/15/15 (train / validasi / test)
  -> statistik referensi per lokasi (dari train)
  -> fitur + StandardScaler
  -> Isolation Forest (produksi), LOF dan IQR (pembanding)
  -> ambang skor + aturan lokasi baru/jarang
  -> is_anomaly + reasons
  -> paket FastAPI (POST /score, GET /health)
```

**Fitur model**

| Fitur | Penjelasan |
|---|---|
| `log_total` | `log(1 + total_botol)`. |
| `log_ratio_lokasi` | Log rasio `total_botol` terhadap median lokasi dari data train. |
| `log_ratio_freelancer` | Log rasio `total_botol` terhadap median riwayat freelancer di lokasi itu (dipakai jika ada minimal 5 order sebelumnya di lokasi tersebut, jika tidak memakai median lokasi). |
| `p_lokasi` | Porsi order sebelumnya freelancer di lokasi ini. Nilai netral dipakai jika riwayat kurang dari 20 order. |
| `loc_new`, `loc_rare` | Penanda biner lokasi baru (0 order sebelumnya) atau jarang (porsi di bawah 5%), aktif jika freelancer punya minimal 20 order sebelumnya. |
| `loc_<kategori>` | One-hot kategori lokasi yang ada pada data train. |

Empat fitur numerik pertama distandarkan dengan `StandardScaler` di dalam pipeline scikit-learn. Fitur biner diteruskan apa adanya.

**Aturan keputusan.** Sebuah order ditandai jika skor Isolation Forest mencapai ambang produksi (`0.5853791565956719`) atau memenuhi aturan lokasi baru/jarang. Kategori `Tempat Umum (Acara Umum)` dikeluarkan dari pelatihan dan tidak memicu notifikasi.

**Isi paket ZIP**

| File | Fungsi |
|---|---|
| `api.py` | Layanan FastAPI dengan endpoint `GET /health` dan `POST /score`. |
| `anomaly_model.py` | Validasi data, pembuatan fitur riwayat, dan fungsi scoring yang dipakai bersama oleh Colab dan API. |
| `anomaly_model.joblib` | Pipeline Isolation Forest terlatih, statistik referensi, dan ambang produksi. |
| `requirements.txt` | Versi dependensi dan versi Python yang dipakai saat pelatihan. |
| `model_comparison.csv`, `recall_per_type.csv` | Hasil perbandingan model pada set test. |
| `README.md` | Dokumen ini. |

Status: **pilot**. Semua hasil evaluasi di bawah berasal dari dataset sintetis, jadi ambang dan metrik perlu divalidasi ulang pada data penjualan nyata sebelum dijadikan acuan akhir.

## Technical summary

This package contains the trained Isolation Forest pipeline and the FastAPI scorer. Isolation Forest scores each eligible order using quantity, location, and freelancer history. An order also receives a review alert if it satisfies the explicit new- or rare-location rule. The rule starts at 20 eligible past orders for a freelancer. A count of zero at the current location means new. A nonzero share strictly below 5% means rare.

The owner-review pilot uses a model cutoff of **0.5854** (stored as `0.5853791565956719`). The API loads this cutoff from the included model artifact and applies the location rule independently. The Colab also reports the stricter validation-tuned configuration for comparison. Revalidate the pilot cutoff if you retrain on a different dataset.

`Tempat Umum (Acara Umum)` is excluded from model and scaler fitting, location references, and all alerts on orders in that category. Public-event reports still count toward each freelancer's all-sales history. The exported pipeline was trained on synthetic data.

## Dataset

### Sumber dan karakteristik

| Properti | Keterangan |
|---|---|
| File | `sales_master_5750.csv` |
| Jenis | Dataset **sintetis** yang disediakan oleh tim Data Science. Bukan data penjualan nyata. |
| Ukuran | 5.750 transaksi |
| Label | `is_anomaly` (0 atau 1) dan `anomaly_type`, dipakai sebagai ground truth untuk memilih parameter dan evaluasi. Label tidak dipakai saat melatih Isolation Forest. |
| Data pribadi | Tidak ada kolom nama atau kontak yang dipakai. Freelancer hanya dikenali lewat `freelancer_id`. |
| Pembentukan | Notebook ini tidak membuat data. Proses pembangkitan data sintetis dan penetapan labelnya dilakukan oleh tim Data Science. Notebook hanya membaca CSV tersebut dan memvalidasinya. |

### Kolom yang dibaca pipeline

| Kolom | Tipe | Keterangan |
|---|---|---|
| `transaction_id` | teks | ID unik transaksi. Duplikat ditolak. |
| `tanggal_jual` | timestamp | Tanggal dan jam penjualan lengkap. Timestamp tanpa offset dibaca sebagai WIB (`Asia/Jakarta`). |
| `freelancer_id` | teks | ID freelancer. |
| `lokasi_penjualan` | teks | Kategori lokasi penjualan. |
| `total_botol` | integer | Jumlah botol terjual dalam satu laporan. Harus bilangan bulat positif. |
| `is_anomaly` | 0 atau 1 | Label anomali. |
| `anomaly_type` | teks | Jenis anomali (lihat tabel di bawah). |

### Kategori lokasi

Ada tujuh kategori lokasi. Enam kategori dipakai untuk pelatihan: `Acara Organisasi`, `Area Kampus`, `Area Perkantoran`, `Car Free Day`, `Event Komunitas`, dan `Penjualan Langsung`. Kategori ketujuh, `Tempat Umum (Acara Umum)`, dikeluarkan dari pelatihan model, scaler, dan statistik referensi. Transaksinya tetap dihitung dalam riwayat freelancer. Dari 4.024 baris train, 3.741 baris dipakai untuk melatih model.

### Jenis anomali

Jumlah di bawah adalah banyaknya anomali pada set test. Deskripsi merupakan interpretasi dari nama tipe pada dataset.

| `anomaly_type` | Jumlah di test | Interpretasi |
|---|---|---|
| `global_extreme` | 9 | Jumlah botol sangat besar dibanding sebagian besar transaksi. |
| `contextual_extreme` | 8 | Jumlah botol sangat besar untuk lokasi atau riwayat freelancer terkait. |
| `contextual_subtle` | 6 | Penyimpangan halus yang baru terlihat jika konteks lokasi atau freelancer diperhitungkan. |
| `distribution_tail` | 6 | Nilai di ekor distribusi jumlah botol. |
| `rare_location` | 38 | Penjualan di lokasi baru atau jarang bagi freelancer tersebut. |
| **Total** | **67** | 7,8% dari 863 transaksi test. |

### Pembagian data

Pembagian dilakukan menurut urutan waktu agar model tidak "melihat masa depan". Transaksi dengan timestamp yang sama selalu berada pada partisi yang sama.

| Partisi | Jumlah transaksi | Fungsi |
|---|---|---|
| Train | 4.024 (3.741 dipakai untuk fit) | Melatih model, scaler, dan statistik referensi per lokasi. |
| Validasi | 863 | Memilih ambang pembanding dan jumlah tetangga (k) LOF. |
| Test | 863 | Laporan metrik akhir. |

### Pemrosesan sebelum pemodelan

1. Validasi kolom wajib, keunikan `transaction_id`, kelengkapan jam pada `tanggal_jual`, dan nilai `total_botol` serta `is_anomaly`.
2. Konversi timestamp ke UTC, lalu urutkan transaksi menurut waktu.
3. Hitung riwayat setiap freelancer dari transaksi dengan timestamp yang lebih awal saja: `prior_orders`, `prior_orders_at_location`, dan `prior_location_median`.
4. Hitung median, Q1, dan Q3 per lokasi dari data train saja.
5. Bentuk fitur, lalu standarkan fitur numerik dengan `StandardScaler`.

### Keterbatasan

- Karena data sintetis, metrik yang tinggi pada dataset ini kemungkinan lebih optimistis daripada kinerja pada data nyata. Pola anomali pada data nyata bisa berbeda.
- Set test hanya berisi 67 anomali, sehingga satu transaksi yang meleset menggeser recall sekitar 1,5 poin persentase.
- Ambang produksi harus dievaluasi ulang jika model dilatih ulang pada dataset lain.

## Perbandingan Model

### Protokol evaluasi

Enam konfigurasi dibandingkan dengan metrik yang sama pada set test yang sama. Statistik referensi dan model di-fit pada train. Ambang pembanding dipilih pada validasi berdasarkan F1 dengan batas notifikasi 12% (untuk IQR, kandidat ambang 0 sampai 30 dengan langkah 0,25). Jumlah tetangga LOF dipilih dari {35, 100, 200, 300, 500} berdasarkan AP validasi dan hasilnya k = 300. Isolation Forest memakai 300 pohon dan `random_state=42`. Ambang konfigurasi produksi adalah nilai pilot tetap yang sama dengan ambang Isolation Forest hasil pemilihan pada validasi.

Konfigurasi yang dibandingkan:

| Konfigurasi | Penjelasan |
|---|---|
| IQR per lokasi | Skor `(total_botol - Q3) / IQR` per lokasi. Tidak memakai riwayat freelancer. |
| Baseline gabungan | IQR per lokasi ditambah aturan lokasi baru/jarang. |
| Isolation Forest | Isolation Forest saja, tanpa aturan lokasi. |
| LOF | Local Outlier Factor (`novelty=True`, k = 300) pada fitur yang sama. |
| IF + aturan lokasi (ambang ketat) | Isolation Forest dengan ambang yang dituning pada validasi, ditambah aturan lokasi. |
| **IF + aturan lokasi (produksi)** | Isolation Forest dengan ambang pilot `0.5854`, ditambah aturan lokasi. |

### Hasil pada set test

| Konfigurasi | Ambang | Precision | Recall | F1 | FPR | Notifikasi | Rasio notifikasi | AP |
|---|---|---|---|---|---|---|---|---|
| IQR per lokasi | 10,75 | 1,000 | 0,418 | 0,589 | 0,000 | 28 | 3,2% | 0,519 |
| Baseline gabungan | 12,00 | 1,000 | 0,970 | 0,985 | 0,000 | 65 | 7,5% | 1,000 |
| Isolation Forest | 0,5854 | 0,985 | 0,970 | 0,977 | 0,001 | 66 | 7,6% | 0,995 |
| LOF | 1,1395 | 0,768 | 0,940 | 0,846 | 0,024 | 82 | 9,5% | 0,913 |
| IF + aturan lokasi (ambang ketat) | 0,6045 | 1,000 | 0,896 | 0,945 | 0,000 | 60 | 7,0% | 0,999 |
| **IF + aturan lokasi (produksi)** | **0,5854** | **0,985** | **0,985** | **0,985** | **0,001** | **67** | **7,8%** | **0,999** |

Precision adalah porsi notifikasi yang memang anomali. Recall adalah porsi anomali yang berhasil ditandai. F1 adalah rata-rata harmonik keduanya. FPR adalah porsi transaksi normal yang salah ditandai. AP (Average Precision) menilai kualitas peringkat skor tanpa bergantung pada satu ambang. Angka lengkap tersimpan di `model_comparison.csv`.

### Recall per jenis anomali (set test)

| `anomaly_type` | n | IQR | Baseline gabungan | Isolation Forest | LOF | IF + aturan (ketat) | **IF + aturan (produksi)** |
|---|---|---|---|---|---|---|---|
| `contextual_extreme` | 8 | 1,000 | 1,000 | 1,000 | 1,000 | 1,000 | **1,000** |
| `contextual_subtle` | 6 | 0,833 | 0,667 | 1,000 | 1,000 | 0,333 | **1,000** |
| `distribution_tail` | 6 | 1,000 | 1,000 | 0,833 | 1,000 | 0,500 | **0,833** |
| `global_extreme` | 9 | 1,000 | 1,000 | 1,000 | 1,000 | 1,000 | **1,000** |
| `rare_location` | 38 | 0,000 | 1,000 | 0,974 | 0,895 | 1,000 | **1,000** |

Angka lengkap tersimpan di `recall_per_type.csv`.

### Alasan memilih konfigurasi produksi

Isolation Forest dengan aturan lokasi dipilih sebagai model produksi karena:

1. **Keseimbangan terbaik antara recall dan false alarm.** Konfigurasi ini menandai 66 dari 67 anomali dengan hanya 1 notifikasi salah, dan rasio notifikasinya 7,8%, jauh di bawah batas 12%.
2. **Lebih baik dari LOF.** LOF menghasilkan sekitar 19 notifikasi salah dengan precision 0,768 dan FPR 2,4%. Konfigurasi produksi hanya 1 notifikasi salah dan AP-nya lebih tinggi (0,999 berbanding 0,913).
3. **Lebih baik dari IQR saja.** IQR per lokasi hanya menangkap 41,8% anomali karena tidak memakai riwayat freelancer. Ia gagal total pada `rare_location` (recall 0,000).
4. **Lebih peka daripada ambang ketat.** Ambang ketat mencapai precision 1,000 tetapi recall turun ke 0,896. Ia melewatkan sebagian besar `contextual_subtle` (recall 0,333) dan setengah `distribution_tail` (0,500). Ambang produksi hanya menambah 7 notifikasi dan seluruhnya masih dalam batas beban.
5. **Aturan lokasi melengkapi model.** Isolation Forest saja menghasilkan recall 0,970 dan melewatkan sebagian `rare_location`. Dengan aturan lokasi, `rare_location` tertangkap semua (1,000).

Catatan: pada dataset ini, baseline gabungan (IQR + aturan lokasi) memiliki F1 yang sama pada tiga angka desimal (0,985). Perbedaannya hanya satu transaksi. Baseline melewatkan dua `contextual_subtle`, sedangkan konfigurasi produksi melewatkan satu `distribution_tail`. Isolation Forest tetap dipilih karena menilai jumlah botol bersama lokasi dan riwayat freelancer sekaligus dan tidak bergantung pada satu aturan univariat per lokasi, sehingga lebih mudah menangkap anomali kontekstual. Selisih sekecil ini pada 67 anomali belum cukup kuat untuk menyimpulkan bahwa salah satunya lebih unggul secara umum, jadi pilihan tersebut perlu diuji ulang pada data nyata.

## Sumber Data dan Atribusi

Proyek ini tidak memanggil API data publik atau layanan eksternal saat pelatihan maupun scoring, dan tidak memakai data pribadi. Item yang dipakai:

| Item | Jenis | Sumber | Lisensi | Dipakai untuk |
|---|---|---|---|---|
| `sales_master_5750.csv` | Dataset sintetis | Tim Data Science proyek ini (data internal, tidak dipublikasikan) | Internal proyek | Pelatihan, validasi, dan evaluasi model |
| Isolation Forest | Algoritma | Liu, F. T., Ting, K. M., Zhou, Z.-H. (2008). *Isolation Forest*. IEEE ICDM 2008 | Publikasi ilmiah | Model utama |
| Local Outlier Factor | Algoritma | Breunig, M. M., Kriegel, H.-P., Ng, R. T., Sander, J. (2000). *LOF: Identifying Density-Based Local Outliers*. ACM SIGMOD 2000 | Publikasi ilmiah | Model pembanding |
| scikit-learn | Library | https://scikit-learn.org. Pedregosa et al. (2011), JMLR 12, 2825-2830 | BSD-3-Clause | `IsolationForest`, `LocalOutlierFactor`, `StandardScaler`, `ColumnTransformer`, metrik evaluasi |
| pandas | Library | https://pandas.pydata.org | BSD-3-Clause | Pemrosesan data dan fitur riwayat |
| NumPy | Library | https://numpy.org | BSD-3-Clause | Komputasi numerik |
| SciPy | Library | https://scipy.org | BSD-3-Clause | Dependensi scikit-learn |
| joblib | Library | https://joblib.readthedocs.io | BSD-3-Clause | Menyimpan dan memuat model |
| threadpoolctl | Library | https://github.com/joblib/threadpoolctl | BSD-3-Clause | Dependensi scikit-learn |
| Matplotlib | Library | https://matplotlib.org | Matplotlib License | Grafik perbandingan di notebook (tidak termasuk dalam paket API) |
| FastAPI | Library | https://fastapi.tiangolo.com | MIT | Layanan REST API |
| Pydantic | Library | https://docs.pydantic.dev | MIT | Validasi request dan response |
| Uvicorn | Library | https://www.uvicorn.org | BSD-3-Clause | Menjalankan server API |
| Google Colab | Lingkungan eksekusi | https://colab.research.google.com | Ketentuan layanan Google | Menjalankan notebook pelatihan |

## Run the scoring service

Extract the entire ZIP into one directory. Use the Python major and minor version indicated in `requirements.txt`. Install the dependencies and start the private service.

```bash
python -m pip install -r requirements.txt
python -m uvicorn api:app --host 127.0.0.1 --port 8000
```

`GET /health` reports the model version. `/docs` shows the request and response schema. `POST /score` uses the included `anomaly_model.joblib` by default. Deploy the bundled API and model together.

## Full-stack changes

1. Store the actual sale time in `tanggal_jual`, down to seconds or finer, using a timezone-aware database column such as PostgreSQL `TIMESTAMPTZ`. Send it as ISO 8601 with an offset, for example `2026-12-10T10:05:00+07:00`. If existing records have only a date, recover their actual times where possible. Keep unresolved date-only records out of this timestamp-based feature calculation.
2. When scoring a validated order, query the authoritative sales database for reports already saved at scoring time. Use the same `freelancer_id`, `tanggal_jual < current tanggal_jual`, and a different `transaction_id`. Count each report once. Reports must have valid input fields. Owner verification is a separate process, so pending reports qualify. Query a database view or table that can see recent commits. Use canonical location categories matching the order form and training CSV.
3. Build the three history fields below from that same query result. Send them with the new order to the scoring service. Compute aggregates on the server, using a single snapshot. The scoring service uses the trusted aggregates supplied by the backend.
4. Store `is_anomaly`, `reasons`, `scoring_status`, and `model_version` with the order. Show one owner-review notification per transaction ID when `is_anomaly` is true and display all reasons together. Update the dashboard reason mapping to handle `ISOLATION_FOREST_ANOMALY`, `NEW_LOCATION_FOR_FREELANCER`, and `RARE_LOCATION_FOR_FREELANCER`. Display `model_score` as a combined anomaly score if needed. It covers both quantity and history. Handle scoring failures separately from the owner's review decision.

### Example history query

The PostgreSQL example assumes `sales` contains one input-valid report per unique transaction ID. With a staging table, add its input-validity predicate. Bind parameters through the database driver. `$1` is freelancer ID, `$2` is the current full timestamp, `$3` is the current transaction ID, and `$4` is the current location.

```sql
WITH history AS (
    SELECT lokasi_penjualan, total_botol
    FROM sales
    WHERE freelancer_id = $1
      AND tanggal_jual < CAST($2 AS timestamptz)
      AND transaction_id <> $3
)
SELECT
    COUNT(*) AS prior_orders,
    COUNT(*) FILTER (WHERE lokasi_penjualan = $4) AS prior_orders_at_location,
    CASE
        WHEN COUNT(*) FILTER (WHERE lokasi_penjualan = $4) >= 5
        THEN percentile_cont(0.5) WITHIN GROUP (ORDER BY total_botol)
             FILTER (WHERE lokasi_penjualan = $4)
        ELSE NULL
    END AS prior_location_median
FROM history;
```

Send the counts as JSON integers. Send the median as a JSON number when there are at least five earlier orders in the same location, and as `null` otherwise. The model falls back to the fitted location median below five. Orders sharing the current timestamp are excluded. The current order can be scored before or after its insert because the query excludes its ID. Use the saved order timestamp on retries. Reuse a stored successful score to avoid duplicate review notifications.

### Example request

A freelancer has 20 earlier orders, including one in `Area Kampus`. A sale at another location is saved at 10:00. At 10:05, a new `Area Kampus` order sees 21 prior orders and one at the current location. The share is 1/21 or about 4.76%, which triggers a rare-location reminder. With 20 prior orders it would be exactly 5%.

```json
{
  "order": {
    "transaction_id": "ORD-0105",
    "tanggal_jual": "2026-12-10T10:05:00+07:00",
    "freelancer_id": "FL-01",
    "lokasi_penjualan": "Area Kampus",
    "total_botol": 8
  },
  "history": {
    "prior_orders": 21,
    "prior_orders_at_location": 1,
    "prior_location_median": null
  }
}
```

The response has `scoring_status: "excluded_location"` for public events. A location without a training reference receives `"no_training_reference"`. In that case the Isolation Forest score is null and the location-history rule can still flag the order. Handle the two statuses explicitly when presenting the result to the owner.
