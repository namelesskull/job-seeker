---
name: job-seeker
description: Alur lengkap mencari lowongan dan melamar kerja untuk semua bidang: minta upload CV, pastikan Gmail dan LinkedIn sudah login (atau minta user import browser lewat Browser options > Import), audit CV ATS-friendly, cari lowongan lewat postingan dan people search LinkedIn (kandidat yang TIDAK open to work), verifikasi perusahaan, utamakan apply via career portal website resmi atau email (hindari LinkedIn Jobs), lalu buat draft dan kirim hanya setelah konfirmasi eksplisit pengguna. Gunakan saat pengguna minta cari loker, melamar kerja, atau menyiapkan lamaran.
---

# Job Seeker

Alur generik job seeking (semua bidang, bukan hanya software engineer). Path skill relatif terhadap
folder ini; workspace root adalah `../../..` dan berisi CV user.

## 0. Ground rules

- Jangan pernah klik **Send / Submit** sebelum user mengonfirmasi eksplisit draft final + lampiran
  (atau field form final).
- Jangan fabrikasi kualifikasi, metrik, gelar, sertifikasi, kesediaan relokasi, izin kerja,
  ketersediaan, atau gaji.
- Semua klaim lamaran harus berasal dari CV yang diupload atau fakta yang dikonfirmasi user.
  Jika user minta menambah skill yang belum ada di CV, tambahkan di email/form, sebutkan bahwa
  CV masih belum mencantumkannya, dan jangan edit CV diam-diam.
- Jangan simpan password, token, atau session data di skill/referensi.
- Komunikasi dengan user dalam Bahasa Indonesia, ringkas dan jelas.
- Hanya gunakan file CV terbaru yang diupload user. Jangan melampirkan CV versi lama di workspace
  kecuali user memintanya.

Referensi:
- `references/cv-ats-checklist.md` — checklist audit ATS.
- `references/search-and-apply-snippets.md` — snippet LinkedIn/people search, cek login browser,
  endpoint ATS, upload lampiran, verifikasi.
- `references/application-draft.md` — template draft email/form generik.

## 1. Syarat awal: minta user upload CV dulu

Sebelum mencari lowongan, pastikan CV sudah ada.

1. Cek workspace root untuk file CV dari user.
2. Jika belum ada file CV yang jelas (atau user belum menyebut CV mana yang dipakai), **minta user
   upload CV dulu**. Jangan lanjut ke pencarian lowongan sebelum CV tersedia.
3. Setelah ada, verifikasi file:
   - `pdfinfo <file>` — jumlah halaman, ukuran, format.
   - `pdftotext -layout <file> -` — teks terbaca (bukan scan).
   - `pdffonts <file>` — font ter-embed.
   - Catat nama file persis sebagai lampiran resmi.
4. Tanyakan target karier sekilas bila belum jelas: bidang/role yang dicari, lokasi yang
   diinginkan (termasuk remote), preferensi onsite/hybrid, negara yang dipertimbangkan, dan
   apakah bersedia relokasi/butuh visa.

## 2. Pastikan browser Gmail dan LinkedIn sudah login

Gunakan tab browser yang ada dan periksa status login sebelum riset.

1. Cek `tools.browser.tabs.list()` untuk tab Gmail (`mail.google.com`) dan LinkedIn
   (`linkedin.com`), atau buka URL-nya.
2. Verifikasi login lewat elemen yang hanya muncul saat login:
   - Gmail: inbox tampil dan tombol tulis (`Tulis` / `Compose`) tersedia.
   - LinkedIn: feed/profil tampil, tombol navigasi akun terlihat, atau halaman search bisa diakses
     tanpa redirect ke login.
3. Jika salah satunya belum login / belum ada sesi browser:
   - **Minta user import browser** lewat menu browser: titik tiga di pojok kanan atas browser
     → **Browser options** → **Import**.
   - Jelaskan bahwa ini agar sesi Gmail/LinkedIn yang sudah login di browser user terbawa.
   - Jangan minta password atau mencoba login sendiri, dan jangan gunakan akun lain.
4. Jika Gmail belum login, email tidak bisa dikirim lewat akun user; tawarkan apply via form/portal
   saja, atau tunggu user menyelesaikan import.

## 3. Audit CV ATS-friendly

Setelah CV ada dan browser siap, audit CV sebelum mulai melamar (detail di
`references/cv-ats-checklist.md`).

Cek minimal:
- Teks bisa dibaca mesin (`pdftotext` tidak kosong) dan urutan baca wajar.
- Satu kolom, tanpa tabel/teks dalam gambar/text box untuk informasi penting.
- Heading standar dan konsisten (`Summary`, `Experience`, `Skills`, `Education`, dst.).
- Info kontak berupa teks biasa di body (nama, email, telepon, lokasi, LinkedIn/portal).
- Tanggal konsisten, bullet point ringkas, kata kunci sesuai role target.
- Tidak ada grafik/rating skill, ikon penting, atau font aneh.
- Panjang wajar (umumnya 1–2 halaman), tidak ada link/domain nonaktif.

Jika CV belum ATS-friendly atau bisa diperbaiki:
1. Sampaikan temuan spesifik dan tawarkan revisi dari Anda.
2. Minta data yang menurut Anda belum dicantumkan: pencapaian terukur, tools/skill yang
   relevan, portofolio/GitHub/link karya, sertifikasi, rentang kerja yang kosong, ringkasan
   profil, atau pencapaian kuantitatif lain. Jangan mengarang pengganti.
3. Jika user setuju, revisi CV (buat file baru / backup file lama dulu) dan verifikasi ulang
   dengan `pdftotext`, `pdfinfo`, `pdffonts` sebelum dipakai melamar.

## 4. Cari lowongan lewat postingan dan people search LinkedIn

Jangan gunakan menu LinkedIn Jobs untuk melamar (lihat aturan apply di langkah 5). Sumber
pencarian: **postingan LinkedIn** dan **people search**.

### 4a. Postingan (posts)

- Cari di LinkedIn content search, filter `past-week`, sort `date_posted`.
- Query generik sesuai role/bidang + sinonim (contoh: `lowongan <role>`, `hiring <role>`,
  `lowongan <role> remote`, `hiring <role> <negara>`). Sesuaikan dengan CV user.
- Buka postingan lengkap bila terpotong; ekstrak nama perusahaan, role, lokasi, syarat, dan
  cara melamar (email/portal/link).
- Resolve link shortener (`lnkd.in`, `bit.ly`, dll.) dengan curl `-sL`.
- Verifikasi email recruiter (domain, MX) dan pastikan lowongannya nyata.

### 4b. People search (kandidat yang TIDAK open to work)

- Cari orang dengan role mirip (bukan kandidat yang tampil sebagai #opentowork) untuk menemukan
  perusahaan yang relevan.
- Deteksi `open to work` / `#opentowork` dari teks kartu dan alt foto; **buang** kandidat yang
  open to work.
- Dari tiap orang: ambil perusahaan asal → kunjungi website perusahaan → cari halaman careers /
  portal rekrutmen / email resmi.
- Verifikasi opening nyata di career page/portal resmi atau ATS perusahaan (lihat endpoint ATS di
  `references/search-and-apply-snippets.md`). Jangan biarkan postingan kedaluwarsa/tutup lolos.

### 4c. Filter kecocokan

Untuk setiap role catat: judul, perusahaan, lokasi/work mode (remote/hybrid/onsite), gaji bila
tercantum, syarat utama, match vs gap terhadap CV (termasuk syarat gelar, level, bahasa, izin
kerja), dan cara apply. Prioritaskan lowongan remote/lokasi yang user inginkan dan jalur apply
yang sesuai (portal resmi/email).

## 5. Shortlist dan minta user memilih

Tampilkan shortlist ringkas (5–10 role) dalam tabel Bahasa Indonesia. Jangan lebih-lebihkan
kecocokan; tulis gap atau ketidaksesuaian apa adanya. Sertakan untuk role yang dilewati alasan
singkatnya. Tunggu user memilih nomor role yang ingin dilamar.

## 6. Utamakan apply via career portal resmi atau email

Urutan prioritas:
1. **Career portal di website resmi perusahaan** (termasuk portal ATS yang ditautkan dari career
   page resmi).
2. **Email** (alamat resmi/recruiter yang terverifikasi).
3. LinkedIn Easy Apply / LinkedIn Jobs hanya sebagai pilihan terakhir, dan hanya bila user
   menyetujuinya; utamakan tetap melapor lewat portal/email bila tersedia.

Hindari apply dari LinkedIn Jobs. Jika satu-satunya lowongan yang ditemukan hanya ada di LinkedIn
Jobs, coba cari jalur resmi di website perusahaan dulu; bila tidak ada, sampaikan keterbatasan
itu ke user sebelum lanjut.

## 7. Draft lamaran

Buat draft email atau jawaban form sesuai role dan jalur apply (template di
`references/application-draft.md`).

- Role umum: sesuaikan isi dengan bidang user; jangan memaksakan istilah software engineering.
- Ambil 2–3 kalimat bukti dari CV (pengalaman, skill yang cocok, 1–2 pencapaian nyata).
- Jika user memilih apply via portal: siapkan semua field form (nama, email, telepon, lokasi,
  pertanyaan kualifikasi/visa, upload CV, message/cover letter).
- Jika email: siapkan Kepada, Subjek (`Application for <Job Title> - <Nama>`), lampiran CV,
  dan isi.
- Jika postingan meminta hal tambahan (contoh: link portofolio, daftar proyek, cerita studi
  kasus), minta data tersebut ke user; jangan dikarang.
- Sebutkan item yang belum bisa diklaim (izin kerja, relokasi, ketersediaan, gaji) dan minta
  konfirmasi user.

## 8. Tampilkan draft final, tunggu konfirmasi eksplisit, lalu kirim

Tampilkan ke user:
- Untuk email: Kepada, Subjek, Lampiran (nama file + ukuran), Isi.
- Untuk portal: ringkasan semua field + isi message/cover letter + lampiran.
- Contoh pertanyaan penutup: `Kirim sekarang?` / `Submit lamaran sekarang?`

Hanya lanjut setelah user memberi konfirmasi eksplisit setelah draft final ditampilkan. Jika
draft berubah, tampilkan ulang dan minta konfirmasi lagi.

Pengiriman:
- Email: buat draft di Gmail (compose), isi penerima, subjek, isi, lampirkan CV lewat input file
  tersembunyi; verifikasi penerima, subjek, lampiran, dan isi; klik Kirim; cek di folder Sent.
- Portal: isi form, pilih jawaban pertanyaan preliminer sesuai konfirmasi user, upload CV,
  submit, lalu verifikasi halaman sukses/konfirmasi dan catat statusnya.

Setelah terkirim, laporkan ke user: perusahaan, role, jalur apply, lampiran, waktu, dan status
(sukses / di folder Sent / pesan konfirmasi). Sertakan catatan bila ada asumsi (misalnya jawaban
visa) atau langkah berikutnya (tes/assessment, cek email/spam).
