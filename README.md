# Dashboard PPG Kutai Timur

Satu halaman berisi 5 dashboard (tab): Orang Tua (Bimbingan & Monitoring), Muda/i, Kelas Reguler, KBM Desa, KBM Kelompok.

```
index.html          <- halaman utama (link yang dibagikan)
logo.png, favicon.png
dashboards/
  bimbingan.html
  muda-mudi.html
  kelas-reguler.html
  kbm-desa.html
  kbm-klp.html
```

## Pasang di GitHub Pages
1. Buat repository baru di GitHub (mis. `dashboard-ppg`), lalu unggah SEMUA isi folder ini (index.html harus di root repo).
2. Repo > Settings > Pages > Source: "Deploy from a branch" > Branch `main` / folder `/ (root)` > Save.
3. Tunggu 1-2 menit. Link: `https://USERNAME.github.io/dashboard-ppg/`
4. Link langsung ke tab: tambahkan `#bimbingan`, `#muda-mudi`, atau `#kelas-reguler`.

## Memperbarui
Ganti file di folder `dashboards/` lalu commit. Data diambil langsung dari Google Sheets (CSV publikasi); jika gagal, ditampilkan data tersimpan.
