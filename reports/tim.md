# Laporan Tim — Kelompok 5 (MedSync Analytics), Kasus 05: Akses Layanan dan Tenaga Kesehatan

Satu dokumen bersama. Angka harus dapat ditarik ulang dari `data/silver`, `data/gold`, dan `log-keputusan.csv` yang sudah di-commit.

## Ringkasan
Tim menangani Kasus 05 yang mengintegrasikan tiga seri utama BPS (`var1402` unmet need pelayanan kesehatan, `var2279` kepemilikan JKN, dan `var1477` kepadatan tenaga kesehatan) dengan empat seri pembanding nasional WHO GHO (`HWF_0001`, `HWF_0006`, `UHC_INDEX_REPORTED`, dan `FINPROTECTION_CATA_TOT_10_POP`) menjadi lapisan Silver (1.541 baris) dan Gold (`panel_provinsi` 1.710 baris, `nasional_periode_seri` 96 baris, `rekonsiliasi_nasional` 76 baris). Temuan utama kualitas data menunjukkan tidak ada duplikasi kunci dan seluruh 10 aturan validasi serta kesesuaian lineage Gold–Silver (1.448 baris `terisi`) lolos penuh, namun masih terdapat celah panel provinsi–periode (terutama provinsi pemekaran `9200, 9500, 9600, 9700` dan rincian `var1477`) serta 85,5% baris rekonsiliasi nasional (65/76) yang belum terjelaskan akibat minimnya irisan periode dan perbedaan definisi/cakupan antar-sumber.

## Data dan lineage
Sumber raw: 13 berkas di `data/raw/` (7 BPS, 4 WHO GHO CSV, 1 WHO JSON indikator, 1 WHO JSON). Format mentah: CSV (BPS/WHO GHO) dan JSON (WHO metadata). Manifest: `data/raw/MANIFEST.csv`. `_berkas_raw` dan `_sha256_raw` diambil dari manifest via `src.common.manifest`/pemuatan pipeline, bukan ditulis tangan. Snapshot 2026-10-20; tidak ada tarik ulang API pada Sprint 2 ini.

**Pilihan basis data:** SQLite dipilih untuk Silver dan Gold (`data/silver/silver.sqlite`, `data/gold/gold.sqlite`) karena portabel (file tunggal), tanpa server, mendukung PK/CHECK/indeks untuk integritas skema, dan dapat direproduksi oleh `python pipeline.py` dengan dependensi standar Python `sqlite3` + pandas. JSON mentah tetap disimpan di `data/raw/` sebagai bronze/provenance karena mempertahankan struktur asli sumber; tabel relasional dipakai untuk Silver/Gold karena mudah divalidasi, dijoin, dan diquery. Perbandingan dan alasan detail: `sprint/sprint-1/capstone/alasan_basis_data.md`.

## Masalah data dan penanganannya 

Seluruh angka pada bagian ini dihitung dari `data/silver/silver.csv` dengan skrip `sprint/sprint-1/capstone/audit_profil.py`. Jalankan dari root repository menggunakan `python sprint/sprint-1/capstone/audit_profil.py`; hasil rinci (termasuk daftar sel/tahun yang hilang) ditulis ke `sprint/sprint-1/capstone/audit_profil.txt`. Silver yang diaudit berisi 1.541 baris, 7 seri, 39 kode wilayah unik, dan 0 duplikat pada kunci Silver.

Perlu dibedakan bahwa profil_ringkasan.txt merupakan hasil profiling pada saat pemuatan Silver pertama, sedangkan audit_profil.txt merupakan hasil audit ulang terhadap file Silver yang sama, yaitu data/silver/silver.csv. Perbedaan jumlah baris per seri pada kedua ringkasan disebabkan oleh perbedaan cakupan penghitungan. Ringkasan awal mencakup data nasional dan provinsi, sedangkan perhitungan celah panel BPS pada audit hanya mencakup data provinsi dengan mengecualikan kode wilayah 9999 (INDONESIA). Dengan demikian, perbedaan angka tersebut tidak menunjukkan penggunaan sumber Silver yang berbeda, melainkan perbedaan cakupan observasi yang dihitung.

Berdasarkan hasil audit, data Silver yang digunakan terdiri atas 1.541 baris, 7 seri, 39 kode wilayah unik, dan tidak ditemukan duplikasi pada kunci Silver. Hasil ini menjadi dasar dalam penyusunan ringkasan kualitas data dan identifikasi permasalahan data pada laporan. 

| No | Masalah | Bukti/angka dan cara penarikan ulang | Penanganan/keputusan | Alternatif yang ditolak | Status/ID log |
|---:|---|---|---|---|---|
| 1 | Agregat nasional tercampur dengan unit provinsi | Kolom `wilayah_kode` menggunakan `9999` untuk INDONESIA. Silver memiliki 39 kode wilayah unik; kode nasional dipisahkan sehingga unit provinsi dianalisis tersendiri. | Pisahkan `9999` sebagai agregat nasional; 38 provinsi menjadi unit analisis provinsi. | Mencampurkan agregat nasional dengan data provinsi atau hanya menggunakan nama wilayah. | K-001 |
| 2 | Celah panel provinsi×periode — var1402 | Dari Silver: 38 provinsi × 11 tahun (2015–2025) × 1 rincian = 418 sel yang diharapkan. Observasi provinsi = 382; celah = 418 − 382 = **36 sel**. Audit mencantumkan kode wilayah dan tahun yang tidak ada: 9200, 9500, 9600, 9700 pada 2015–2023 (4 × 9). | Tidak diimputasi di Silver; sel kosong pada 4 provinsi baru Papua (2022–2023) dipertahankan sebagai `missing`, dan grid dimulai tahun 2015. | Mengisi dengan nol, membagi nilai provinsi Papua sebelumnya, atau melakukan imputasi. | K-012, K-019 |
| 3 | Celah panel — var2279 | Dari Silver: 38 provinsi × 4 tahun (2022–2025) × 1 rincian = 152 sel yang diharapkan. Observasi provinsi = 148; celah = 152 − 148 = **4 sel**, yaitu kode 9200, 9500, 9600, 9700 pada 2022. | Pertahankan observasi sumber sebagai `missing` tanpa imputasi; grid dimulai tahun 2022 sesuai awal ketersediaan seri. | Membentuk grid sebelum 2022 dan menganggapnya sebagai `missing`, atau mengimputasi 4 provinsi baru Papua. | K-012, K-013, K-021 |
| 4 | Celah panel dan rincian tidak penuh — var1477 | Dari Silver: 34 provinsi × 3 tahun (2016–2018) × 10 rincian = 1.020 sel yang diharapkan. Observasi = 918; celah = 1.020 − 918 = **102 sel**. Audit menghitung **68 kombinasi wilayah-tahun** tidak lengkap: 34 kombinasi memiliki 9 rincian pada 2017 dan 34 kombinasi memiliki 8 rincian pada 2018. Empat kode 9200, 9500, 9600, 9700 tidak muncul pada seri ini. | Pertahankan observasi sumber; 102 kategori yang tidak muncul dicatat sebagai kategori tidak teramati (`kategori_tidak_tersedia`), bukan `missing` atau nol. Daftar rinci wilayah-tahun tersedia di `audit_profil.txt`. | Mengisi kategori yang tidak muncul dengan nol atau melakukan imputasi. | K-014, K-020 |
| 5 | Rincian nasional var1477 tidak lengkap | Silver memuat **8 baris nasional**, seluruhnya pada 2018. Dari 10 rincian yang ada pada seri provinsi, rincian nasional yang tidak tersedia adalah “Ahli Teknologi Laboratorium Medik” dan “Pekarya”. | Rekonsiliasi nasional dibatasi pada rincian dan periode yang tersedia; rincian yang tidak tersedia tidak diimputasi. | Mengimputasi rincian nasional yang tidak tersedia dari rata-rata provinsi. | — |
| 6 | Satuan var1477 tidak eksplisit pada CSV mentah dan pemetaan katalog | Catatan K-004 dan K-009 menyatakan satuan ditetapkan sebagai kepadatan per 100.000 penduduk berdasarkan metadata BPS; nilai Silver menyimpan satuan `kepadatan per 100.000 penduduk`. Ini bukan jumlah orang absolut. | Tetapkan satuan `kepadatan per 100.000 penduduk` secara konsisten; konversi ke per 10.000 hanya untuk pasangan rekonsiliasi yang definisinya sebanding. | Mengasumsikan nilai sebagai jumlah orang absolut atau memakai satuan kosong / per 10.000 secara langsung. | K-004, K-009 |
| 7 | Celah dan perubahan pada seri pembanding WHO | Dari Silver nasional: FINPROTECTION 20 observasi (1999–2021), tahun hilang 2000, 2003, 2008; HWF_0001 13 observasi (1993–2023), 18 tahun hilang; HWF_0006 13 observasi (1992–2023), 19 tahun hilang; UHC 24 observasi (2000–2023), tanpa tahun hilang dalam rentang. HWF_0006 berubah dari 30,89 (2018) menjadi 37,81 (2019), selisih 6,92 atau 22,40%. Daftar tahun hilang tersedia di `audit_profil.txt`. | Pertahankan observasi yang tersedia. Perubahan HWF_0006 ditandai sebagai indikasi yang perlu diperiksa terhadap metadata, bukan otomatis kesalahan atau patahan definisi. | Menginterpolasi tahun hilang atau menghapus titik perubahan tajam. | — |
| 8 | Disagregasi pembanding dan keterbandingan definisi | Silver nasional memuat 20 observasi FINPROTECTION setelah pemilihan dimensi TOTAL. Pasangan var1402–UHC dan var2279–FINPROTECTION berkaitan secara konteks, tetapi konstruk/definisinya berbeda. Jumlah baris mentah dan jumlah kombinasi dimensi sebelum filter tidak dihitung ulang dari Silver karena `data/raw/` dikecualikan oleh `.gitignore`. | Filter `DIM_DEG_URB=TOTAL` sebagaimana dicatat dalam skrip pemuat; pasangan dengan konsep terkait tetapi definisi berbeda dilaporkan sebagai kontekstual, bukan disetarakan. | Menyetarakan indikator karena sama-sama terkait SDG 3.8 atau memakai semua disagregasi WHO tanpa filter total. | K-002, K-003, K-011 |
| 9 | Duplikat dan format periode | Pemeriksaan kunci Silver (`sumber`, `seri_kode`, `wilayah_kode`, `periode`, `rincian`, `_berkas_raw`) pada snapshot `2026-10-20` menghasilkan **0 duplikat** dari 1.541 baris. Seri yang dimuat menggunakan `jenis_periode=tahun`. | Pertahankan pemeriksaan kunci pengamatan, identitas snapshot, dan representasi periode tahun pada pemuatan. | Menghapus data lintas snapshot secara otomatis atau merata-ratakan nilai tanpa memeriksa kunci. | K-017 |
| 10 | Rentang nilai yang perlu ditinjau | Profil Silver: var1477 = 0–377 kepadatan per 100.000 penduduk; var1402 = 1,39–10,21 persen; var2279 = 53,49–98,18 persen. Terdeteksi 58 calon anomali statistik yang seluruhnya cocok dengan data mentah BPS. | Pertahankan seluruh 58 calon anomali sebagai *outlier* asli sementara karena seluruh nilai cocok dengan sumber mentah dan tidak ada bukti galat input. | Menghapus atau mengubah nilai yang berada di luar batas IQR secara otomatis. | K-016, K-018 |

**Batas keterlacakan sumber mentah:** `data/raw/` dikecualikan oleh `.gitignore`. Karena itu, angka jumlah baris mentah FINPROTECTION dan jumlah kombinasi dimensinya sebelum filter tidak dicantumkan sebagai angka yang dapat ditarik ulang dari artefak commit. Bukti angka yang digunakan pada tabel di atas berasal dari Silver yang di-commit atau keputusan yang tercatat di `log-keputusan.csv`.

**Keterlacakan:** jalankan `python sprint/sprint-1/capstone/audit_profil.py`. Skrip membaca `data/silver/silver.csv` dan menghasilkan `sprint/sprint-1/capstone/audit_profil.txt`; skrip tidak bergantung pada data mentah yang diabaikan Git.

## Integrasi dan rekonsiliasi

Sumber rekonsiliasi: `data/gold/rekonsiliasi_nasional.csv` (76 baris, 4 pasangan, 11 baris berpasangan dengan nilai di kedua sisi). Angka dihitung ulang dari berkas Gold yang dibuat oleh `python pipeline.py`.

| Pasangan | Seri utama (BPS) | Pembanding (WHO) | Baris | Beririsan | Kategori | Selisih (utama-pembanding) | Penjelasan ringkas |
|---|---|---|---:|---:|---|---|---|
| P1_dokter_hwf0001 | var1477 Dokter Umum (turunan per 10.000) | HWF_0001 medical doctors (per 10.000) | 13 | 1 (2018) | cakupan berbeda; periode lain belum terjelaskan | 2018: 2.1−4.21 = **−2.11** | Satuan disetarakan (/10). Dokter Gigi tidak digabung ke HWF_0001 (K-004, K-007, K-009, K-010, K-025). Selisih dipengaruhi cakupan profesi/sumber/vintage; periode non-beririsan tidak dipaksa sama. |
| P2_perawat_bidan_hwf0006 | var1477 Perawat+Bidan (turunan per 10.000) | HWF_0006 nursing and midwifery (per 10.000) | 13 | 1 (2018) | cakupan berbeda; periode lain belum terjelaskan | 2018: 38.8−30.89 = **+7.91** | Perawat+Bidan dijumlahkan setelah verifikasi definisi WHO (K-004, K-008, K-009, K-010, K-026). Satuan disetarakan. Selisih dapat dipengaruhi cakupan kader/sumber/vintage. |
| P3_var1402_uhc | var1402 unmet need (%) | UHC_INDEX_REPORTED (indeks 0–100) | 26 | 9 (2015–2023) | definisi berbeda; periode lain belum terjelaskan | tidak dihitung (konstruk/skala berbeda) | Kontekstual SDG 3.8.1, bukan padanan numerik. Selisih numerik tidak ditafsirkan sebagai gap langsung (K-002, K-005, K-011, K-027). |
| P4_var2279_finprot | var2279 kepemilikan JKN (%) | FINPROTECTION_CATA_TOT_10_POP (% populasi, TOTAL) | 24 | 0 | belum terjelaskan | tidak ada periode beririsan | Kontekstual SDG 3.8.2, definisi/arah berbeda (K-003, K-006, K-011, K-028): var2279 JKN vs FINPROTECTION_CATA_TOT_10_POP pengeluaran kesehatan katastropik. Semua baris tidak berpasangan periode; diberi dugaan/bukti di `rekonsiliasi_nasional`. WHO difilter DIM_DEG_URB=TOTAL. Tidak dipaksa sama. |

**Catatan:** Nilai `selisih_median` sebesar **2.9** merujuk pada berkas metrik `results/124450019/metrics.json` (dihitung dari 11 baris berpasangan dengan selisih numerik valid; pasangan P3 tidak dihitung karena konstruk/definisi berbeda). Seluruh baris memiliki kategori, dan baris `belum terjelaskan` mencantumkan dugaan serta bukti yang dicari pada kolom `penjelasan` dan `bukti_dicari`.

## Validasi dan reproduksibilitas

Validasi otomatis dijalankan pada tahap akhir `python pipeline.py` melalui modul `src/validasi/__init__.py` dan menyimpan laporan lengkapnya ke `reports/validasi.md`. Pemeriksaan terpisah terhadap skema minimal Silver menggunakan `python -m src.common.skema data/silver/silver.parquet` menghasilkan status **`LOLOS`** (`1.541 baris, 7 seri, 39 wilayah, 7 berkas sumber`).

### Hasil 10 Aturan Validasi Otomatis

| No | Tahap | Aturan Validasi | Status | Detail Hasil |
|---:|---|---|---|---|
| 1 | Silver | Skema minimal Silver | **LOLOS** | 1.541 baris lolos skema |
| 2 | Silver | Rentang nilai persen (0–100) | **LOLOS** | 545 baris dicek, 0 pelanggaran |
| 3 | Silver | Satuan `var1477` baku | **LOLOS** | 926 baris dicek, 0 pelanggaran |
| 4 | Gold | Seluruh tabel Gold tidak kosong | **LOLOS** | `panel=1.710`, `nasional=96`, `rekon=76` |
| 5 | Gold | Kunci `panel_provinsi` unik (`seri_kode`, `wilayah_kode`, `periode`, `rincian`) | **LOLOS** | 1.710 baris dicek, 0 duplikat |
| 6 | Gold | Satuan tunggal per indikator (`seri_kode`) | **LOLOS** | 7 indikator dicek, 0 bersatuan ganda |
| 7 | Gold | Setiap sel Gold yang terisi memiliki pasangan di Silver | **LOLOS** | 632 kunci dicek, 0 tanpa pasangan |
| 8 | Rekonsiliasi | Kategori selisih sesuai taksonomi baku (V4) | **LOLOS** | 76 baris valid (65 `belum terjelaskan`, 9 `definisi berbeda`, 2 `cakupan berbeda`) |
| 9 | Rekonsiliasi | Kelengkapan `penjelasan` & `bukti_dicari` untuk `'belum terjelaskan'` | **LOLOS** | 65 baris lengkap |
| 10 | Penyimpanan | Konsistensi jumlah baris SQL vs Parquet | **LOLOS** | 4/4 tabel sama (`silver=1.541`, `gold_panel_provinsi=1.710`, `gold_nasional_periode_seri=96`, `rekonsiliasi_nasional=76`) |

Selain 10 aturan di atas, pemeriksaan kesesuaian nilai dan lineage pada `panel_provinsi` (`1.448` `terisi`, `148` `struktural`, `102` `kategori_tidak_tersedia`, `12` `missing`) menunjukkan seluruh **1.448 baris** berstatus `terisi` cocok dengan Silver dengan **0** perbedaan pada `nilai_asli`, `_berkas_raw`, dan `_sha256_raw` (rincian lengkap di `reports/validasi.md`).

### Pengujian clean clone

Pengujian dilakukan dari hasil clone baru pada folder terpisah dengan Python virtual environment baru, bukan menggunakan environment dari repositori kerja utama.

Hasil pengujian:
- Instalasi dependensi dari `requirements.txt` berhasil.
- `python unduh_data.py --kasus 5` menghasilkan 13 berkas yang cocok dengan `MANIFEST.csv`.
- `python pipeline.py` berhasil dijalankan dalam waktu **5,42 detik**.
- Seluruh 10 aturan validasi otomatis berstatus **LOLOS**.
- Hasil Silver berjumlah 1.541 baris, Gold panel 1.710 baris, Gold nasional 96 baris, dan rekonsiliasi 76 baris.
- Pemeriksaan skema melalui `python -m src.common.skema data/silver/silver.parquet` berhasil: 1.541 baris, 7 seri, 39 wilayah, dan 7 berkas sumber.

### Perintah Reproduksi

Jalankan perintah berikut dari terminal:

```bash
git clone https://github.com/miqazz/capstone-dw-kelompok-05.git
cd capstone-dw-kelompok-05
python -m venv .venv
# Windows PowerShell:
.venv\\Scripts\\Activate.ps1
# Linux/macOS:
source .venv/bin/activate
pip install -r requirements.txt
python unduh_data.py --kasus 5
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

Hasil pengujian menunjukkan repositori dapat dijalankan dari clone baru menggunakan environment baru tanpa bergantung pada environment atau data lokal dari repositori sebelumnya.

## Pembagian kerja

| Anggota | NIM | Komponen | Tugas sampingan | Bagian laporan yang ditulis |
|---|---|---|---|---|
| MOCH. IQBAL AZ-ZAHIR | 124450052 | Ekstraksi dan lineage | Penjaga Data & Evaluasi | Data dan lineage |
| M. ALSI SYAHRULLOH | 124450092 | Profil dan pembersihan | Reproduksi & Demo | Masalah data dan penanganannya |
| LUCIA ADVENCIA RACHEL NAINGGOLAN | 124450085 | Transformasi dan panel | Integrator | Masalah data (celah panel) & panel Gold |
| ALLISHA | 124450019 | Integrasi, penyimpanan, dan skala | Analis Utama | Integrasi dan rekonsiliasi; pilihan basis data |
| Mufti Maulana | 124450011 | Validasi dan dokumentasi | Koordinator | Validasi dan reproduksibilitas; Ringkasan & Pembagian kerja |=======
| Anggota 1 | 124450011 | Data dictionary (11 kolom) | Dokumentasi struktur data | Data dan lineage |
| Anggota 2 | 124450019 | Rekonsiliasi (4 pasangan, 11 baris overlap) | Analisis perbedaan BPS-WHO | Integrasi dan rekonsiliasi |
| Anggota 3 | 124450052 | Ekstraksi (13 berkas, 6.028 baris raw) | Akuisisi data | Data dan lineage |
| Anggota 4 | 124450085 | Transformasi Silver (10 seri, 1.471 baris) | Pembersihan dan standardisasi | Masalah data dan penanganannya |
| Anggota 5 | 124450092 | Profiling (1.541 baris Silver) | Analisis 12 sel panel kosong dan 58 anomali | Validasi dan reproduksibilitas |
