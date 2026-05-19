# Cara Upload Repository Ini ke GitHub

## Opsi paling mudah: upload lewat website GitHub

1. Buka GitHub dan login.
2. Klik tombol `+` di kanan atas.
3. Pilih `New repository`.
4. Isi nama repository:

```text
open-herbal-growth-os
```

5. Isi deskripsi:

```text
Open-source digital marketing operating system for Indonesian herbal MSMEs.
```

6. Pilih `Public`.
7. Jangan centang `Add a README file`, karena folder ini sudah punya README.
8. Klik `Create repository`.
9. Setelah repository dibuat, pilih `uploading an existing file`.
10. Upload semua isi folder `open-herbal-growth-os` ini.
11. Klik `Commit changes`.

## Opsi lewat Git command line

Jalankan perintah ini dari dalam folder repository:

```bash
git init
git add .
git commit -m "Initial open-source release"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/open-herbal-growth-os.git
git push -u origin main
```

Ganti `YOUR_USERNAME` dengan username GitHub kamu.

## Setelah upload

Tambahkan topik repository di GitHub:

```text
msme, digital-marketing, herbal, affiliate-marketing, marketplace, indonesia, roas, bep, open-source
```

## Link yang bisa dipakai di form Claude

```text
https://github.com/YOUR_USERNAME/open-herbal-growth-os
```

## Catatan penting

Repository ini sebaiknya tetap public, aktif diperbarui, dan tidak berisi data pelanggan asli atau informasi bisnis rahasia.
