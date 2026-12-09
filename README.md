# PDF ke Markdown — Hemat Token Sebelum Kirim ke AI

Skill ini menjelaskan cara mengubah PDF menjadi Markdown atau teks bersih **sebelum** dikirim ke AI, supaya AI hanya memproses isi — bukan font, gambar, kolom, header, tabel, dan margin yang membuang token.

## Isi skill

- Kenapa PDF mentah boros token
- Cara online tanpa install: **cloudconvert.com/pdf-to-md**
- Cara lokal terbaik: **pymupdf4llm** (Markdown asli dengan judul dan tabel)
- Cara lokal ringan: **pdftotext** (teks biasa)
- Cara lokal fleksibel: **PyMuPDF** (Python)
- Peringatan: **pandoc tidak bisa** mengubah PDF menjadi Markdown
- Cara memeriksa hasil konversi dan membersihkan bagian yang tidak perlu
- Kapan konversi tidak perlu dilakukan

## Pakai kapan

Setiap kali mau mengirim dokumen ke AI (Muse, Gemini, ChatGPT, dll.) — ubah dulu ke Markdown atau teks biasa. Jangan kirim PDF mentah kecuali memang dibutuhkan.

Semua perintah lokal di skill ini sudah diuji di Debian/Ubuntu dan berfungsi.

Terinspirasi dari video Sobat Tugas (@sobattugas.ai) tentang hemat token.
