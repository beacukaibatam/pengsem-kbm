# AGENTS_SYNC

## Riwayat perubahan

| Waktu (WIB) | Agen | Berkas | Ringkasan | Status |
| --- | --- | --- | --- | --- |
| 2026-11-29 16:45 | Claude | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html | Diperbarui teks panduan unggah dokumen rental dari "Kendaraan rental resmi..." menjadi "Mohon siapkan untuk mengunggah..." | Selesai |
| 2026-11-29 18:46 | Codex | mockup_single_screen_pengsem.html, mockup_single_screen_pengsem_preview.png | Sederhanakan menjadi satu mockup tanpa pemilih opsi. Kelompokkan unggah dan isian, lewati checklist opsional, dan uji alur utama serta cabang dokumen. | Terverifikasi lokal |
| 2026-11-29 18:52 | Codex | mockup_single_screen_pengsem.html, mockup_panduan_satu_layar.png | Tampilkan seluruh berkas yang relevan dalam satu layar Panduan dan sertakan Surat Pernyataan Komitmen. | Terverifikasi lokal |
| 2026-11-29 18:55 | Codex | mockup_single_screen_pengsem.html, mockup_panduan_satu_layar.png | Sederhanakan petunjuk Dikuasakan dan seragamkan istilah Kuasa Pemohon pada mockup. | Terverifikasi lokal |
| 2026-11-29 19:13 | Codex | mockup_single_screen_pengsem.html, mockup_panduan_satu_layar.png | Sederhanakan teks, beri nomor panduan, gabungkan data terkait, pisahkan cabang leasing dan foto wajib, serta perbarui rute dan keperluan. | Terverifikasi lokal |
| 2026-11-29 19:32 | Codex | mockup_single_screen_pengsem.html | Satukan unggahan Surat Kuasa dan KTP Kuasa Pemohon dalam satu layar. | Terverifikasi lokal |
| 2026-11-29 19:36 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html | Terapkan dua slot unggah Surat Kuasa dan KTP Kuasa Pemohon berdampingan pada Tahap 1. | Terverifikasi lokal |
| 2026-11-29 19:51 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, server.py | Terapkan alur mockup terakhir ke portal. Panduan bernomor satu layar, layar isian terkait, unggahan kuasa dan leasing, alamat NPWP, durasi 1–45 hari, serta dua foto wajib terhubung ke alur asli portal. | Terverifikasi lokal |
| 2026-11-29 20:04 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, server.py | Siapkan backend lebih dulu dengan kompatibilitas formulir lama, lalu rilis alur mockup terakhir ke GitHub Pages. | Rilis melalui main |
| 2026-11-29 20:27 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html | Perbaiki Kembali pada panel pertama. Tahap 1 kembali ke pertanyaan awal, tahap berikutnya ke panel terakhir tahap sebelumnya. | Uji lokal lulus, rilis melalui main |
| 2026-11-29 20:52 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html | Pulihkan unggah KTP, pertahankan pratinjau identitas, ringkas judul dan badge, serta aktifkan seleksi teks pada judul KTP. | Uji lokal lulus, rilis melalui main |
| 2026-11-29 20:57 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html | Gunakan viewport dinamis pada formulir HP dan cegah perpindahan pertanyaan memicu scroll buatan. | Uji lokal lulus, rilis melalui main |
| 2026-11-29 21:10 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, server.py, AGENTS_SYNC.md | Ringkas Tahap 2 Kepemilikan untuk layar HP, wajibkan panduan sebelum unggah, ubah urutan daftar dokumen menjadi kolom kiri lalu kanan, dan hentikan koreksi tebakan OCR pada NIK/nama KTP/NPWP. | Uji sintaks lulus, siap rilis |
| 2026-11-29 21:52 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html | Hapus tombol Panduan ganda dan sisakan satu tombol Lanjut yang membuka halaman panduan dokumen. | Siap rilis |
| 2026-11-29 22:05 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, server.py, AGENTS_SYNC.md | Perbarui label tangan pertama dan ubah cabang Keluarga Inti menjadi unggah KK tanpa Surat Kuasa, dengan pencocokan KTP Kuasa Pemohon terhadap anggota KK. | Uji sintaks lulus, siap rilis |
| 2026-11-29 22:30 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, AGENTS_SYNC.md | Ringkas kartu pilihan agar tidak memanjang mengikuti kartu lain, perbaiki teks rental menjadi foto/hasil pindai KTP penyewa, dan membakukan istilah pindai serta beberapa kalimat agar sesuai kaidah Bahasa Indonesia. | Siap rilis |
| 2026-11-29 22:42 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, AGENTS_SYNC.md | Gabungkan dua pertanyaan onboarding dalam satu layar, rapatkan kartu dan kontrol pada desktop/ponsel, serta arahkan satu tombol lanjut ke panduan dokumen untuk mengurangi area kosong. | Uji sintaks lulus, siap rilis |
| 2026-11-29 23:20 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, server.py, AGENTS_SYNC.md | Pindahkan status pengurusan ke registrasi dengan pilihan Pemohon atau Kuasa Pemohon, dukung kapasitas beberapa pemohon pada akun kuasa, serta sesuaikan narasi dan akses pengajuan berulang. | Uji sintaks lulus, siap rilis |
| 2026-11-29 23:35 | Codex | mockup_registrasi_peran_3opsi.html, AGENTS_SYNC.md | Buat tiga alternatif mockup ringkas untuk pilihan Pemohon dan Kuasa Pemohon dengan tampilan interaktif, responsif, dan konsisten dengan gaya portal. | Terverifikasi lokal |
| 2026-11-29 23:42 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, mockup_registrasi_peran_3opsi.html, AGENTS_SYNC.md | Hilangkan label Daftar sebagai, buat persetujuan satu baris, dan bedakan narasi Pemohon serta Kuasa Pemohon secara eksplisit. | Uji sintaks lulus |
| 2026-11-29 23:48 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, mockup_registrasi_peran_3opsi.html, AGENTS_SYNC.md | Seragamkan dua pilihan peran menjadi Pemohon dan Kuasa Pemohon dengan keterangan singkat sesuai arahan. | Uji sintaks lulus |
| 2026-11-29 23:55 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, AGENTS_SYNC.md | Pindahkan tombol Hapus Akun ke dalam kotak profil Pemohon di bawah nama akun agar header lebih ringkas. | Uji sintaks lulus |
| 2026-11-29 23:58 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, server.py, AGENTS_SYNC.md | Hapus tampilan kapasitas kuasa, izinkan Kuasa Pemohon non-keluarga memantau pengajuan dan membuat pengajuan baru melalui dashboard, serta tampilkan narasi Syarat/Ketentuan/Kebijakan Privasi yang berbeda sesuai peran. | Uji sintaks lulus |
| 2026-11-30 00:05 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, AGENTS_SYNC.md | Ringkas label tombol autentikasi menjadi “Masuk” dan “Daftar”. | Uji sintaks lulus |
| 2026-11-30 00:10 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, mockup_registrasi_peran_3opsi.html, AGENTS_SYNC.md | Hapus keterangan tambahan di bawah pilihan Pemohon dan Kuasa Pemohon agar tampilan lebih ringkas. | Uji sintaks lulus |
| 2026-11-30 00:20 | Codex | index.html, Formulir_Pemohon_CEISA_PENGSEM_KBM.html, AGENTS_SYNC.md | Susun pilihan Pemohon/Kuasa Pemohon di bagian paling atas registrasi, tampilkan pertanyaan identitas setelah peran dipilih, dan berikan judul konteks sesuai peran yang dipilih. | Uji sintaks lulus, siap rilis |

## 6. Checklist

- [x] Satu mockup ringkas sampai tahap unggah dan simulasi pengajuan.
- [x] Alur utama tanpa scroll pada empat ukuran layar yang diuji.
- [x] Kedua HTML produksi zero-diff. Kompilasi Python lulus.
- [x] Panduan menampilkan seluruh daftar berkas sekaligus untuk skenario milik sendiri, belum balik nama, dan kuasa/rental pada empat ukuran layar yang diuji.
- [x] Petunjuk Dikuasakan diringkas dan label Kuasa Pemohon konsisten di mockup.
- [x] Koreksi istilah, pengelompokan identitas dan kendaraan, leasing, rute, foto wajib, serta navigasi tanpa scroll pada ukuran layar yang diuji.
- [x] Kedua slot unggah Kuasa Pemohon muat tanpa scroll pada 360 × 640 setelah berkas dipilih.
- [x] Kedua slot produksi berdampingan pada desktop dan ponsel. HTML zero-diff dan kompilasi Python lulus.
- [x] Alur portal dari Panduan hingga berkas pendukung teruji tanpa overflow pada viewport 360 × 640, 390 × 667, dan 1366 × 768 dengan koneksi eksternal diblokir.
- [x] Validasi server menolak durasi di luar 1–45 hari dan pengajuan web yang hanya memiliki satu foto wajib. JavaScript, Python, dan zero-diff lulus.
- [x] Siapkan rilis backend dan frontend dalam commit terpisah, dengan menjaga kompatibilitas selama transisi.
- [x] Uji klik tombol Kembali di ponsel dan pastikan isian tetap tersimpan dalam sesi.
- [x] Uji pemilih berkas KTP/NPWP, tampilan pratinjau, dan ringkas header kartu identitas.
- [x] Uji ukuran viewport HP dan navigasi pertanyaan setelah perbaikan tinggi area browser.
- [x] Dua pertanyaan onboarding ditampilkan dalam satu layar gabungan dengan tata letak rapat desktop/ponsel.
- [x] Peran Pemohon/Kuasa Pemohon dipilih saat registrasi dan kuasa dapat membuat beberapa pengajuan aktif sesuai kapasitas akun.
- [x] Pilihan peran registrasi tampil paling atas; pertanyaan identitas dan judul konteks baru tampil setelah peran dipilih.
