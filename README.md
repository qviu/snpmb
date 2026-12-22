# snpmb.com — Portal Info SNPMB

Portal informasi **independen** seputar SNPMB (SNBP, UTBK-SNBT, dan seleksi mandiri PTN).
Bukan situs resmi: pendaftaran dan pengumuman resmi hanya ada di [snpmb.id](https://snpmb.id).

Situs ini berupa satu halaman statis yang di-hosting di GitHub Pages dengan domain `snpmb.com`.

## Isi repository

| File | Fungsi |
|---|---|
| `index.html` | Seluruh halaman portal (HTML, CSS, dan JavaScript dalam satu file) |
| `CNAME` | Domain kustom untuk GitHub Pages (`snpmb.com`) |
| `.nojekyll` | Menyajikan file apa adanya tanpa diproses Jekyll |

## Counter pengunjung

Counter tidak berjalan di GitHub Pages karena membutuhkan PHP. Halaman ini memanggil
`counter.php` yang dipasang terpisah di hosting PHP, di `https://api.snpmb.com/counter.php`.

Alamatnya diatur di `index.html`:

```html
<meta name="counter-url" content="https://api.snpmb.com/counter.php">
```

Kosongkan `content=""` untuk menyembunyikan counter. Jika counter tidak bisa dihubungi,
kotaknya otomatis tersembunyi dan halaman tetap berfungsi normal.

## Mengaktifkan GitHub Pages

1. **Settings → Pages** → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
2. Kolom **Custom domain** terisi `snpmb.com` dari file `CNAME`.
3. Atur DNS domain:

   | Tipe | Nama | Nilai |
   |---|---|---|
   | A | `snpmb.com` | `185.199.108.153` |
   | A | `snpmb.com` | `185.199.109.153` |
   | A | `snpmb.com` | `185.199.110.153` |
   | A | `snpmb.com` | `185.199.111.153` |
   | CNAME | `www` | `qviu.github.io` |
   | A | `api` | IP hosting PHP (tempat `counter.php`) |

4. Setelah DNS terverifikasi, centang **Enforce HTTPS**.

## Memperbarui isi

Edit `index.html`, lalu commit ke branch `main`. GitHub Pages memperbarui situs dalam beberapa menit.
Perbarui juga tanggal "Diperbarui" di bagian atas halaman dan "Terakhir diperbarui" di footer.
