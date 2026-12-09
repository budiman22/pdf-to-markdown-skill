---
name: pdf-to-markdown
description: Convert PDFs to clean Markdown or plain text before sending them to AI, so the AI reads only structured content instead of wasting tokens on fonts, images, layout, and other formatting.
---

# PDF ke Markdown — Hemat Token Sebelum Kirim ke AI

## Kenapa ini penting

Setiap kali PDF dikirim langsung ke AI, AI harus memproses bukan hanya isi teksnya, tapi juga semua elemen format yang tidak perlu: font, gambar, kolom, header, tabel, margin, dan tata letak halaman. Semua itu menghabiskan token dan biaya — padahal AI hanya butuh isinya.

Mengubah PDF menjadi Markdown dulu membuat AI menerima teks bersih dan terstruktur saja. Hasilnya: token lebih hemat, AI lebih mudah memahami, dan jawaban lebih akurat.

**Aturan praktis:** sebelum mengirim dokumen apa pun ke AI (Muse, Gemini, ChatGPT, dll.), ubah dulu ke Markdown atau teks biasa. Jangan kirim PDF mentah kecuali memang dibutuhkan (misalnya dokumen yang harus dilihat persis seperti aslinya).

## Prasyarat

- Untuk cara online: browser dan koneksi internet saja, tanpa install apa-apa.
- Untuk cara lokal: Python 3 dan `pip`. Perintah install di bawah sudah diuji di Debian/Ubuntu.

## Cara 1 — Online, tanpa install (paling mudah)

Pakai **cloudconvert.com/pdf-to-md** (gratis):

1. Buka https://cloudconvert.com/pdf-to-md
2. Upload file PDF
3. Pilih format output **Markdown**
4. Download hasilnya (file `.md`)
5. Kirim file `.md` itu ke AI, atau salin isinya ke chat

Cocok untuk: satu-dua dokumen, di HP atau komputer mana pun, tanpa install apa-apa.

## Cara 2 — Lokal, hasil Markdown asli (paling bagus)

Pakai **pymupdf4llm** — library Python yang mengubah PDF menjadi Markdown dengan judul, paragraf, dan tabel yang dikenali. Sudah diuji dan berfungsi.

Install dulu:

```bash
pip install --break-system-packages pymupdf4llm
```

(Kalau pakai virtual environment, hapus `--break-system-packages` dan install di dalam venv.)

Konversi satu file:

```bash
python3 -c "import pymupdf4llm; open('dokumen.md','w').write(pymupdf4llm.to_markdown('dokumen.pdf'))"
```

Konversi banyak file sekaligus:

```bash
python3 -c "
import pymupdf4llm, glob
for pdf in glob.glob('*.pdf'):
    md = pdf[:-4] + '.md'
    open(md, 'w').write(pymupdf4llm.to_markdown(pdf))
    print('Selesai:', md)
"
```

Hasil yang diharapkan: file `.md` dengan judul memakai `#`, paragraf utuh, dan tabel dalam format Markdown. Perintah di atas sudah diuji pada PDF contoh dan menghasilkan Markdown yang benar.

## Cara 3 — Lokal, teks biasa (paling ringan)

Kalau Markdown tidak perlu dan teks biasa sudah cukup, pakai **pdftotext** dari paket `poppler-utils`. Sudah terpasang di kebanyakan sistem Debian/Ubuntu; kalau belum:

```bash
sudo apt install poppler-utils
```

Konversi:

```bash
pdftotext dokumen.pdf dokumen.txt
```

Hasilnya file `.txt` berisi teks dokumen. Perintah ini sudah diuji dan berfungsi. Catatan: di akhir file ada karakter form-feed (`\f`) dari pemisah halaman — hapus saja kalau mengganggu.

## Cara 4 — Lokal, Python PyMuPDF (paling fleksibel)

Kalau butuh kontrol lebih (misalnya hanya halaman tertentu, atau digabung dengan script lain), pakai **PyMuPDF** langsung:

```bash
pip install --break-system-packages pymupdf
```

```python
import pymupdf
doc = pymupdf.open('dokumen.pdf')
text = '\n'.join(page.get_text() for page in doc)
open('dokumen.md', 'w').write(text)
```

Sudah diuji dan berfungsi. Catatan: di PyMuPDF versi baru, pakai `import pymupdf` (bukan `import fitz` — nama lama itu sudah deprecated).

## Yang TIDAK berfungsi — jangan pakai cara ini

**Pandoc tidak bisa mengubah PDF menjadi Markdown.** Pandoc bisa membuat PDF, tapi tidak bisa membaca PDF sebagai input. Perintah `pandoc dokumen.pdf -o dokumen.md` akan gagal dengan pesan `Unknown input format pdf`. Gunakan pymupdf4llm (Cara 2) atau pdftotext (Cara 3) sebagai gantinya.

## Periksa hasil konversi sebelum dikirim

- Buka file `.md` hasil konversi, baca sekilas: apakah teks utamanya lengkap dan berurutan?
- Tabel dan gambar sering rusak saat konversi — kalau tabelnya penting, periksa manual dan perbaiki, atau kirim tabel itu saja sebagai teks.
- Hapus bagian yang tidak perlu: header/footer berulang, nomor halaman, watermark, dan teks boilerplate. Semakin bersih, semakin hemat token.
- Kalau konversi menghasilkan teks acak-acakan (biasanya PDF hasil scan tanpa OCR), PDF itu perlu OCR dulu — cara di atas tidak bisa, pakai `ocrmypdf` atau kirim sebagai gambar.

## Kapan TIDAK perlu konversi

- Dokumennya memang harus dilihat persis seperti aslinya (tanda tangan, stempel, layout resmi).
- PDF-nya hanya 1 halaman pendek — hematnya tidak seberapa.
- AI yang dituju memang meminta PDF langsung (misalnya untuk analisis layout).

## Catatan

- Skill ini terinspirasi dari video Sobat Tugas (@sobattugas.ai) tentang hemat token dengan konversi PDF ke Markdown.
- Prinsipnya umum: AI hanya butuh **isi**, bukan **format**. Semakin bersih inputnya, semakin hemat token dan semakin bagus jawabannya.
- Semua perintah lokal di skill ini sudah diuji di Debian/Ubuntu dan berfungsi.
