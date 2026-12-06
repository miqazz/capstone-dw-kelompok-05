# AI_LOG — Data Alchemist (Kelompok 05)

Satu baris per pemakaian AI yang bermakna (ChatGPT, Claude, Copilot, Bravais, dan sejenisnya).
Ringkas dan jujur; transkrip penuh tidak diminta. Yang dinilai bukan "pakai AI atau tidak",
melainkan "mengerti atau tidak" — isi kolom terakhir dengan apa yang Anda ubah dari keluarannya.

| Tanggal | Siapa (NIM) | Alat | Untuk apa | Apa yang diubah dari keluarannya |
|---|---|---|---|---|
| 2026-11-08 | 124450019 | ChatGPT | Menyusun langkah unduh dan verifikasi paket data Kasus 05 (Sprint 0) | Perintah `python unduh_data.py --kasus 5` saya jalankan sendiri; jumlah 13 berkas dan sha256 saya cocokkan ke `data/raw/MANIFEST.csv`, bukan menyalin angka dari jawaban AI |
| 2026-11-08 | 124450019 | ChatGPT | Merumuskan aturan pemetaan wilayah (kode BPS dan agregat 9999) | Hasilnya saya tulis ulang menjadi K-001 dan saya cek ke kolom `wilayah_id` data mentah serta skema Silver; 38 provinsi dipisahkan dari 9999 |
| 2026-11-18 | 124450019 | ChatGPT | Memahami alur `pipeline.py` dan merancang tabel Silver | Draf DDL saya tulis ulang menjadi `sql/silver.sql` dengan PK/CHECK; saya uji muat sendiri sampai 1.541 baris dan 0 duplikat kunci |
| 2026-11-18 | 124450019 | ChatGPT | Menelaah metadata BPS/WHO untuk satuan dan definisi profesi (K-004–K-011) | Klaim satuan saya verifikasi ke JSON metadata BPS/WHO; saya koreksi satuan var1477 (per 100.000), konversi ke per 10.000, dan memastikan Dokter Gigi tidak digabung ke HWF_0001 |
| 2026-11-19 | 124450019 | ChatGPT | Membaca hasil profiling celah panel dan calon anomali | Angka saya hitung ulang lewat `sprint/sprint-1/capstone/audit_profil.py`; saya bedakan missing dalam grid vs periode di luar cakupan dan menuliskannya di K-012–K-021 |
| 2026-11-24 | 124450019 | ChatGPT | Menyusun draf implementasi `src/ekstraksi`, `src/silver`, `src/gold`, dan `src/validasi` untuk Sprint 2 | Kode saya sesuaikan sendiri: filter `DIM_DEG_URB=TOTAL`, konversi satuan, dan aturan pasangan kontekstual; hasil 76 baris rekonsiliasi saya validasi lewat pipeline |
| 2026-11-24 | 124450019 | ChatGPT | Membantu memperbaiki bug variabel `hasil` di `pipeline.py` dan menyusun cek SQL vs Parquet | Saya jalankan `python pipeline.py`; status 4/4 tabel sesuai saya cek ke `reports/validasi_jumlah_baris.csv`, bukan dari keluaran AI |
| 2026-11-27 | 124450019 | ChatGPT | Menyusun draf kalimat bagian validasi dan rekonsiliasi untuk laporan tim | Saya tarik ulang angka dari `data/gold/rekonsiliasi_nasional.csv` dan `results/124450019/metrics.json`, lalu menyesuaikan penjelasan dengan K-002–K-011 |
