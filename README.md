# Capstone Data Wrangling — Kasus 05: Akses Layanan dan Tenaga Kesehatan

Repositori ini merupakan proyek Capstone Data Wrangling Program Studi Sains Data, Institut Teknologi Sumatera (ITERA). Proyek mengolah data indikator akses layanan dan tenaga kesehatan di Indonesia dari Badan Pusat Statistik (BPS) dan World Health Organization (WHO).

- Mata kuliah: Data Wrangling
- Kasus: 05 — Akses layanan dan tenaga kesehatan
- SDG: 3 — Kehidupan Sehat dan Sejahtera
- Klaster: A — Pangan dan kesehatan
- Pembimbing: Ardika Satria

## Tujuan dan pertanyaan analisis

Proyek ini bertujuan membangun pipeline pengolahan data yang dapat dijalankan ulang dari data mentah hingga menghasilkan data Silver dan Gold yang siap dianalisis.

Pertanyaan yang menjadi fokus analisis:

1. Bagaimana gambaran indikator kebutuhan layanan kesehatan yang belum terpenuhi, kepesertaan JKN, dan ketersediaan tenaga kesehatan di Indonesia?
2. Bagaimana cakupan wilayah, periode, dan kategori pada setiap indikator?
3. Bagaimana pola data kosong dan kandidat pencilan pada indikator yang dianalisis?
4. Bagaimana keterbandingan indikator BPS dengan indikator WHO berdasarkan definisi, satuan, periode, dan cakupan data?

## Sumber data

Data berasal dari dua sumber utama:

- **BPS:** indikator kebutuhan layanan kesehatan yang belum terpenuhi (`var1402`), kepesertaan JKN (`var2279`), dan tenaga kesehatan (`var1477`).
- **WHO Global Health Observatory (GHO):** indikator cakupan layanan kesehatan universal, perlindungan finansial, dan tenaga kesehatan.

Snapshot data yang digunakan berasal dari periode pengambilan 17–20 Oktober 2026. Paket data terdiri dari 13 berkas mentah, yaitu 7 berkas BPS dan 6 berkas WHO (4 CSV dan 2 JSON).

Data mentah diunduh ulang menggunakan `unduh_data.py` dan diverifikasi melalui manifest SHA-256. Data mentah tidak disimpan di repositori.

## Alur pengolahan data

Pipeline mengikuti alur Bronze → Silver → Gold → SQL → Rekonsiliasi.

1. **Bronze:** mengunduh dan menyimpan snapshot data mentah dari sumber, beserta informasi manifest dan SHA-256.
2. **Silver:** mengekstraksi berbagai format data, menyeragamkan struktur kolom, memprofilkan data, dan melakukan pembersihan tanpa menghilangkan informasi penting.
3. **Gold:** membentuk panel data, memisahkan data nasional, dan menyiapkan seri utama untuk analisis.
4. **SQL:** menyimpan hasil pengolahan melalui skema SQL. Berkas database lokal tidak di-commit dan dapat dibentuk ulang melalui pipeline.
5. **Rekonsiliasi:** membandingkan indikator BPS dengan indikator WHO serta mendokumentasikan perbedaan definisi, cakupan, dan satuan.

## Hasil utama

Hasil eksekusi pipeline menghasilkan:

| Komponen | Hasil |
|---|---:|
| Berkas data mentah | 13 |
| Baris Silver | 1.541 |
| Seri pada Silver | 7 |
| Kode wilayah pada Silver | 39 |
| Baris panel Gold | 1.710 |
| Baris data nasional Gold | 96 |
| Baris rekonsiliasi Gold | 76 |
| Kandidat pencilan yang ditandai | 58 |
| Sel kosong pada grid panel | 12 |

### Temuan profil dan pembersihan

- Indikator `var1402` memiliki 22 kandidat pencilan berdasarkan pemeriksaan IQR.
- Indikator `var1477` memiliki 36 kandidat pencilan.
- Indikator `var2279` tidak memiliki kandidat pencilan berdasarkan pemeriksaan tersebut.
- Sebanyak 12 sel kosong pada grid panel berkaitan dengan cakupan wilayah hasil pemekaran provinsi di Papua.
- Data kosong struktural dan kategori yang tidak tersedia dibedakan dari sel kosong pada grid panel. Keduanya tidak otomatis dianggap sebagai kesalahan data.
- Kandidat pencilan dipertahankan dan ditandai untuk pemeriksaan lebih lanjut, bukan langsung dihapus.

### Temuan rekonsiliasi

Empat pasangan indikator BPS dan WHO diperiksa:

1. Dokter umum BPS (`var1477`) dibandingkan dengan WHO `HWF_0001`.
2. Perawat dan bidan BPS (`var1477`) dibandingkan dengan WHO `HWF_0006`.
3. Kebutuhan layanan kesehatan yang belum terpenuhi (`var1402`) dibandingkan secara kontekstual dengan indeks cakupan layanan kesehatan universal WHO.
4. Kepesertaan JKN (`var2279`) dibandingkan secara kontekstual dengan indikator perlindungan finansial WHO.

Perbandingan tenaga kesehatan memerlukan penyesuaian satuan dari per 100.000 penduduk menjadi per 10.000 penduduk. Pada data nasional tahun 2018, selisih dokter umum sebesar -2,11 dan selisih gabungan perawat serta bidan sebesar +7,91 per 10.000 penduduk.

Tidak semua indikator dapat dibandingkan secara langsung. Perbedaan definisi, cakupan, dan periode dicatat sebagai batasan interpretasi, bukan dipaksakan menjadi nilai yang setara.

## Struktur repositori

```text
unduh_data.py          milik starter — unduh paket kasus dari Release dan periksa sha256
pipeline.py            satu perintah reproduksi: ekstraksi -> silver -> gold -> validasi
src/common/            manifest (lineage sha256) dan skema (pemeriksa Silver) milik starter — jangan diubah;
                        hasil: results/<nim>/metrics.json untuk bukti artefak di Workbench

src/ekstraksi/         tahap 1: pembaca tiap format
src/silver/            tahap 2–4: profil, pembersihan, penyeragaman
src/gold/              tahap 4–6: reshape panel, integrasi pembanding, penyimpanan SQL
src/skala/             tahap 7: arsip WDI 142 rilis (buat sendiri)
src/validasi/          tahap 8: skema pandera/Great Expectations
data/silver/, data/gold/   keluaran (boleh di-commit bila < 20 MB)
log-keputusan.csv      setiap keputusan wrangling: apa, alternatif yang ditolak, alasan, dampak baris
docs/data-dictionary.md    kamus data Silver dan Gold
results/<nim>/metrics.json   angka hasil komponen: python -m src.common.hasil (tulis ulang semua dari data)
                             atau python -m src.common.hasil <nim> nama=angka ...
reports/tim.md, reports/individu/<nim>.md, AI_LOG.md
```

## Tim

Daftar anggota berdasarkan NIM:

- 124450011
- 124450019
- 124450052
- 124450085
- 124450092

## Dokumentasi

- [Kamus data](docs/data-dictionary.md)
- [Laporan rekonsiliasi nasional](reports/rekonsiliasi-tahap6.md)
- [Dokumentasi validasi](reports/validasi.md)
- [Laporan individu 124450092](reports/individu/124450092.md)
- [Log keputusan wrangling](log-keputusan.csv)
- [Catatan penggunaan AI](AI_LOG.md)

## Cara menjalankan ulang

Pastikan Git dan Python sudah terpasang. Jalankan perintah berikut dari terminal:

```bash
git clone https://github.com/miqazz/capstone-dw-kelompok-05.git && cd capstone-dw-kelompok-05
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python unduh_data.py --kasus 5
python pipeline.py
python -m src.common.skema data/silver/silver.parquet
```

Untuk pengguna Windows PowerShell, aktifkan virtual environment dengan:

```powershell
.venv\Scripts\Activate.ps1
```

Perintah pengunduhan mengambil ulang data mentah sesuai kasus 05 dan memeriksa integritas berkas berdasarkan manifest. Setelah itu, `python pipeline.py` menjalankan proses ekstraksi, Silver, Gold, dan validasi.

Hasil Silver dan Gold disimpan pada folder `data/`. Pemeriksaan skema Silver dapat dijalankan kembali menggunakan perintah terakhir di atas.

## Catatan

- Folder `data/raw/` tidak di-commit karena data mentah dapat diunduh ulang.
- Database SQLite lokal tidak di-commit karena dapat dibentuk kembali melalui pipeline.
- Data Silver dan Gold yang diperlukan untuk pemeriksaan hasil tetap disimpan di repositori.
- Setiap keputusan pengolahan data dicatat dalam `log-keputusan.csv`.
