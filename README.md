# Troubleshooting Matoa

Wrapper statis (GitHub Pages) untuk menampilkan Google Apps Script Web App dalam iframe layar penuh dengan custom domain.

## Struktur File

- `index.html` — Halaman utama berisi iframe full-screen ke Google Apps Script, dilengkapi loading indicator dan penerusan query parameter (`?param=...`).
- `404.html` — Redirect otomatis ke halaman utama jika path tidak ditemukan.
- `.nojekyll` — Menonaktifkan build Jekyll di GitHub Pages agar deployment lebih cepat.

## Penting: Konfigurasi di Google Apps Script

Agar web app bisa tampil di dalam `<iframe>` tanpa diblokir browser (`X-Frame-Options`), pastikan fungsi `doGet(e)` di project Google Apps Script sudah menambahkan `.setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)`:

```javascript
function doGet(e) {
  return HtmlService.createHtmlOutputFromFile("Index")
    .setTitle("Troubleshooting Matoa")
    .addMetaTag("viewport", "width=device-width, initial-scale=1")
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
}
```

Jangan lupa **Deploy → Manage deployments → Edit → New version** setelah mengubah kode GAS.

## Cara Deploy ke GitHub Pages & Custom Domain

1. **Inisialisasi & push ke GitHub:**
   ```bash
   cd troubleshooting-matoa
   git init
   git add .
   git commit -m "Initial commit: GAS iframe wrapper"
   git branch -M main
   git remote add origin https://github.com/<username>/<nama-repo>.git
   git push -u origin main
   ```

2. **Aktifkan GitHub Pages:**
   - Buka repo di GitHub → **Settings** → **Pages**.
   - Pada **Source**, pilih **Deploy from a branch** → branch `main`, folder `/ (root)` → **Save**.

3. **Pasang Custom Domain:**
   - Masih di **Settings** → **Pages** → bagian **Custom domain**, masukkan domain/subdomain kamu (misal `troubleshooting.domainkamu.com`), lalu klik **Save** (GitHub akan otomatis membuat file `CNAME`).
   - Atur DNS di penyedia domain kamu:
     - **Jika pakai subdomain** (misal `troubleshooting.domainkamu.com`): buat record `CNAME` yang mengarah ke `<username>.github.io`.
     - **Jika pakai apex/root domain** (misal `domainkamu.com`): buat 4 `A` record ke IP GitHub Pages:
       - `185.199.108.153`
       - `185.199.109.153`
       - `185.199.110.153`
       - `185.199.111.153`
   - Setelah DNS propagasi dan terverifikasi, centang **Enforce HTTPS**.
