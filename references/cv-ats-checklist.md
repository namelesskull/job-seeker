# CV ATS Checklist

Gunakan untuk audit CV sebelum mencari/melamar. ATS (Applicant Tracking System) membaca teks,
bukan tampilan visual. Semua temuan harus disampaikan spesifik dan dapat diperbaiki.

## Cara cek cepat

```bash
pdfinfo "<file-cv>.pdf"
pdftotext -layout "<file-cv>.pdf" -
pdffonts "<file-cv>.pdf"
```

- `pdftotext` kosong/berantakan → kemungkinan scan/gambar atau layout multi-kolom yang sulit dibaca.
- Periksa urutan hasil ekstrak: apakah nama, kontak, pengalaman, pendidikan terbaca berurutan.
- Cek tautan (`pdftotext`/`strings` atau `pdftotext` metadata) tidak ada domain mati.

## Checklist

- [ ] Satu kolom utama; urutan baca kiri ke kanan atas ke bawah.
- [ ] Teks asli (bukan gambar) untuk semua isi penting.
- [ ] Tanpa tabel, text box, header/footer untuk info penting, atau kolom berdampingan.
- [ ] Heading standar: Summary/Professional Summary, Skills, Work Experience/Experience,
      Education, Projects/Certifications (sesuai bidang).
- [ ] Nama, email, telepon, lokasi, dan LinkedIn/portofolio berupa teks biasa, bukan ikon/logo.
- [ ] Tanggal konsisten (mis. `Month YYYY - Month YYYY`) dan tanpa typo.
- [ ] Bullet point ringkas, diawali kata kerja/aksi, tidak berupa paragraf panjang.
- [ ] File PDF dengan font ter-embed; hindari DOCX yang berubah layout, atau kirim sesuai
      permintaan lowongan.
- [ ] Keyword relevan dengan role target muncul wajar di skill/pengalaman, tanpa keyword stuffing.
- [ ] Tanpa grafik rating skill, bintang, atau progress bar.
- [ ] Panjang wajar (1–2 halaman) dan padat informasi.
- [ ] Tidak ada klaim yang tidak dimiliki/tidak dapat dibuktikan.
- [ ] Jika ada perubahan, simpan versi lama; jangan timpa file asli tanpa izin.

## Jika menemukan masalah

1. Jelaskan temuan spesifik (contoh: "keterampilan masih berupa progress bar sehingga tidak
   terbaca ATS").
2. Jelaskan perbaikan yang ditawarkan.
3. Minta data yang belum ada di CV: pencapaian terukur, tools yang dikuasai, portofolio/link
   karya, sertifikasi, taman kerja, atau klarifikasi gap.
4. Revisi hanya setelah user setuju, lalu cek ulang PDF hasil revisi.
