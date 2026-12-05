# AI_LOG — <Nama tim>

Satu baris per pemakaian AI yang bermakna (ChatGPT, Claude, Copilot, Bravais, dan sejenisnya).
Ringkas dan jujur; transkrip penuh tidak diminta. Yang dinilai bukan "pakai AI atau tidak",
melainkan "mengerti atau tidak" — isi kolom terakhir dengan apa yang Anda ubah dari keluarannya.

| Tanggal | Siapa (NIM) | Alat | Untuk apa | Apa yang diubah dari keluarannya |
|---|---|---|---|---|
| 2026-11-11 | 124450052 | ChatGPT | Membantu pengerjaan reader data BPS CSV/JSON dan transformasi ke format long | Menyesuaikan pembacaan struktur data, pemetaan seri, serta penyimpanan informasi asal berkas |
| 2026-11-12 | 124450011 | Gemini | Merancang penyatuan ekstraksi data mentah BPS dan WHO GHO (Sprint 1 - PR #5) | Menyesuaikan pemetaan kode wilayah dan penggabungan kolom dimensi WHO (`DIM_*`) agar selaras dengan `MANIFEST.csv` |
| 2026-11-12 | 124450052 | ChatGPT | Membantu pengerjaan reader WHO GHO CSV/JSON untuk seri pembanding | Menyesuaikan pembacaan metadata dan dimensi `DIM_*`, termasuk dimensi kosong yang berarti tidak berlaku |
| 2026-11-12 | 124450052 | ChatGPT | Membantu pemeriksaan unduhan data dan integritas berkas menggunakan SHA-256 | Menyesuaikan pemeriksaan hash dengan `MANIFEST.csv` dan pencatatan hasil pada `metrics.json` |
| 2026-11-14 | 124450052 | ChatGPT | Membantu integrasi reader BPS dan WHO ke dalam pipeline ekstraksi | Menyesuaikan alur ekstraksi agar seluruh berkas raw terbaca dan informasi provenance tetap tersimpan |
| 2026-11-16 | 124450011 | Gemini | Merancang penyatuan ekstraksi data mentah BPS dan WHO GHO (Sprint 1 - PR #5) | Menyesuaikan pemetaan kode wilayah dan penggabungan kolom dimensi WHO (`DIM_*`) agar selaras dengan `MANIFEST.csv` |
| 2026-11-18 | 124450011 | Gemini | Menyusun draf transformasi skema Silver dan kerangka `docs/data-dictionary.md` (Sprint 1 - PR #6 & #7) | Memperbaiki daftar nilai unik `rincian`, tipe data kolom, dan pembacaan satuan dari metadata JSON agar lolos `src.common.skema` |
| 2026-11-21 | 124450011 | Gemini | Merancang aturan validasi dasar Silver di `src/validasi/` untuk rentang persen dan satuan `var1477` (Sprint 1) | Menambahkan validasi kamus 10 profesi pada `var1477` dan menyesuaikan argumen `results/124450011/metrics.json` |
| 2026-11-24 | 124450011 | Gemini | Mengintegrasikan aturan validasi Gold & kategori rekonsiliasi V4 dengan kode tim di `src/validasi/__init__.py` (Sprint 2 - #25) | Mempertahankan cek SQL vs Parquet serta aturan `kategori_selisih` dan `belum terjelaskan` dari rekan tim lalu menggabungkannya dengan aturan #25 |
| 2026-11-25 | 124450011 | Gemini | *Debugging* kegagalan aturan satuan `var1477` dan duplikasi kunci `panel_provinsi` pada data terbaru (Sprint 2 - #25) | Mengubah target satuan `var1477` menjadi `'kepadatan per 100.000 penduduk'` dan memperluas kunci unik `panel_provinsi` menjadi `['seri_kode', 'wilayah_kode', 'periode', 'rincian']` |
| 2026-11-25 | 124450052 | ChatGPT | Membantu penyusunan tabel nasional Gold untuk seri BPS dan WHO | Menyesuaikan struktur tabel, mempertahankan `_berkas_raw`, dan menambahkan keterangan `asal_angka` |
| 2026-11-27 | 124450052 | ChatGPT | Membantu revisi keterlacakan asal angka tabel nasional Gold dan penyelesaian konflik Git pada PR #30 | Memperjelas asal angka untuk data agregasi, seri pembanding, dan hasil turunan serta memeriksa kembali hasil penggabungan |
| 2026-11-30 | 124450011 | Gemini | Konsultasi penyelesaian *merge conflict* fungsi `_catat` di `src/validasi/__init__.py` dan perapian format tabel Markdown `reports/validasi.md` (Sprint 2 - #25, PR #31) | Menyesuaikan sendiri logika filter `panel["status"] == "terisi"` agar selaras dengan skema tim di `main`, mengisi rincian angka validasi langsung dari output terminal lokal, serta mengecek ulang kelengkapan `metrics.json` |
| 2026-12-05 | 124450011 | Gemini | Mengecek kelengkapan poin Bagian 5 `reports/tim.md` dan keselarasan format perintah reproduksi di `README.md` (Tugas Akhir - #38) | Menulis ulang narasi dengan kalimat sendiri sesuai hasil kerja komponen, mengoreksi rujukan ID `K-002` dan `K-004` berdasarkan `log-keputusan.csv`, serta memasukkan angka baris dan waktu eksekusi dari pengujian lokal |