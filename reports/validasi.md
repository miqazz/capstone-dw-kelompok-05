# Validasi Pipeline & Hasil Rekonsiliasi (Sprint 2)

## Ringkasan Eksekusi

- **Total aturan validasi:** 10
- **Aturan lolos:** 10/10
- **Silver (`silver`):** 1541 baris
- **Gold (`panel_provinsi`):** 1710 baris
- **Gold (`nasional_periode_seri`):** 96 baris
- **Rekonsiliasi (`rekonsiliasi_nasional`):** 76 baris

## Hasil Lengkap Tiap Aturan Validasi

| No | Tahap | Aturan Validasi | Status | Detail Hasil |
|---:|---|---|---|---|
| 1 | Silver | Skema minimal Silver | **LOLOS** | 1541 baris lolos skema |
| 2 | Silver | Rentang nilai persen (0-100) | **LOLOS** | 545 baris dicek, 0 pelanggaran |
| 3 | Silver | Satuan var1477 baku | **LOLOS** | 926 baris dicek, 0 pelanggaran |
| 4 | Gold | Seluruh tabel Gold tidak kosong | **LOLOS** | panel=1710, nasional=96, rekon=76 |
| 5 | Gold | Kunci panel_provinsi unik (seri_kode, wilayah_kode, periode, rincian) | **LOLOS** | 1710 baris dicek, 0 duplikat |
| 6 | Gold | Satuan tunggal per indikator (seri_kode) | **LOLOS** | 7 indikator dicek, 0 bersatuan ganda |
| 7 | Gold | Setiap sel Gold yang terisi memiliki pasangan di Silver | **LOLOS** | 632 kunci dicek, 0 tanpa pasangan |
| 8 | Rekonsiliasi | Kategori selisih sesuai taksonomi baku (V4) | **LOLOS** | 76 baris valid |
| 9 | Rekonsiliasi | Kelengkapan penjelasan & bukti_dicari untuk 'belum terjelaskan' | **LOLOS** | 65 baris lengkap |
| 10 | Penyimpanan | Konsistensi jumlah baris SQL vs Parquet | **LOLOS** | 4/4 tabel sama |

## Hasil Rekonsiliasi Nasional

### Distribusi Kategori Selisih (V4)

| Kategori Selisih | Jumlah Baris | Proporsi |
|---|---:|---:|
| belum terjelaskan | 65 | 85.5% |
| definisi berbeda | 9 | 11.8% |
| cakupan berbeda | 2 | 2.6% |

## Konsistensi SQL vs Parquet

| Tabel | SQL | Parquet | Status |
|---|---:|---:|---|
| silver | 1541 | 1541 | sama |
| gold_panel_provinsi | 1710 | 1710 | sama |
| gold_nasional_periode_seri | 96 | 96 | sama |
| rekonsiliasi_nasional | 76 | 76 | sama |

## Pemeriksaan Kesesuaian Nilai dan Lineage Gold terhadap Silver

Pemeriksaan tambahan dilakukan dengan mencocokkan baris Gold berstatus `terisi` terhadap data Silver menggunakan kunci:

`(sumber, seri_kode, wilayah_kode, periode, rincian)`.

Hasil pemeriksaan:

| Pemeriksaan | Hasil |
|---|---:|
| Baris Gold berstatus `terisi` | 1.448 |
| Baris hasil pencocokan | 1.448 |
| Baris tidak ditemukan di Silver | 0 |
| Nilai asli berbeda | 0 |
| Path berkas sumber berbeda | 0 |
| SHA-256 berkas sumber berbeda | 0 |

**Kesimpulan:** Seluruh 1.448 baris Gold berstatus `terisi` berhasil dicocokkan dengan Silver. Nilai asli (`nilai_asli`), path berkas sumber (`_berkas_raw`), dan hash sumber (`_sha256_raw`) sesuai dengan data Silver. Tidak ditemukan ketidaksesuaian pada pemeriksaan ini.

## Kriteria Penerimaan Task #21

Task dinyatakan memenuhi kriteria apabila:

1. Gold Panel Provinsi memiliki 1.710 baris dan 15 kolom.
2. Panel memuat 38 provinsi dan tidak memuat kode wilayah nasional 9999.
3. Kunci panel `(seri_kode, wilayah_kode, periode, rincian)` tidak memiliki duplikasi.
4. Distribusi status sesuai hasil pipeline: 1.448 `terisi`, 148 `struktural`, 102 `kategori_tidak_tersedia`, dan 12 `missing`.
5. Seluruh 1.448 baris berstatus `terisi` dapat dicocokkan dengan Silver.
6. Tidak terdapat perbedaan nilai asli, path berkas sumber, maupun SHA-256 antara Gold dan Silver.
7. Jumlah baris SQL dan Parquet konsisten untuk seluruh empat tabel yang diperiksa.
