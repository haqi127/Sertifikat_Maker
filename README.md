# Studio Sertifikat

Web app untuk membuat sertifikat ukuran **A4 lanskap (297 × 210 mm)**, satu per satu atau sekaligus banyak, lalu mengirimkannya ke WhatsApp peserta.

Semuanya berjalan di browser. Tidak perlu server atau database, dan data peserta tidak dikirim ke mana pun.

## Fitur

- 10 gaya: Porselen Gelombang, Porselen Simpul, Porselen Medali, Porselen Pita, Klasik Emas, Modern Biru, Geometri Islami, Akademik, Minimal, Ceria
- Hingga 4 logo (lembaga dan institusi terkait), nomor sertifikat otomatis (`{no}/SRT/...`)
- Hingga 3 penanda tangan, masing-masing dengan gambar tanda tangan (PNG/JPG); latar putih hasil scan bisa dihapus otomatis
- Daftar peserta: tempel dari Excel/Google Sheets atau impor CSV (`Nama, Nomor WA, Peran`)
- Unduh PNG 300 dpi, PDF per peserta, ZIP berisi semua PNG, atau satu PDF gabungan
- Tombol **Kirim WA** membuka chat `wa.me` dengan pesan yang sudah terisi; **Kirim ke berikutnya** untuk kirim berurutan
- Pengaturan dan daftar peserta tersimpan otomatis di browser (localStorage)

## Menjalankan di komputer

Buka `index.html` di browser. Perlu koneksi internet untuk memuat font (Google Fonts) serta pustaka JSZip dan jsPDF (cdnjs).

## Publikasi di GitHub Pages

1. Buat repositori baru di GitHub, misalnya `studio-sertifikat`.
2. Unggah semua file di folder ini (**Add file → Upload files**), lalu **Commit changes**.
3. Buka **Settings → Pages**. Pada *Source*, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Setelah 1–2 menit, aplikasi bisa dibuka di `https://<username>.github.io/studio-sertifikat/`.

Lewat terminal:

```bash
git init
git add .
git commit -m "Studio Sertifikat"
git branch -M main
git remote add origin https://github.com/<username>/studio-sertifikat.git
git push -u origin main
```

## Tentang pengiriman WhatsApp

WhatsApp tidak mengizinkan situs web melampirkan file secara otomatis. Tombol **Kirim WA** membuka chat ke nomor peserta dengan pesan siap kirim (dan bisa sekaligus mengunduh PNG-nya). Lampirkan file itu, lalu tekan kirim. Pengiriman yang sepenuhnya otomatis membutuhkan WhatsApp Business API (berbayar dan butuh server).

## Format CSV

Lihat `contoh-peserta.csv`. Baris judul `Nama,...` dilewati otomatis. Nomor `08…`, `+62…`, atau `62…` dinormalkan menjadi `62…`.
