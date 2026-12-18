# YouTube ×12

Aplikasi web statis untuk memutar video YouTube yang sama pada 12 panel.

## Menjalankan

Dari folder aplikasi, jalankan:

```sh
python3 -m http.server 8000
```

Buka `http://localhost:8000` di browser, tempel URL video YouTube, lalu pilih **Putar 12 video**.

Pemutar memakai autoplay tanpa suara karena kebijakan browser. Mengaktifkan audio, autoplay, atau pemutaran yang benar-benar serempak dapat dibatasi oleh browser maupun YouTube.

Jika YouTube menampilkan **Error 153**, halaman dibuka dari preview editor/file lokal atau server yang tidak mengirim HTTP Referer. Buka melalui browser dari alamat HTTP/HTTPS; untuk penggunaan umum, host folder ini di layanan hosting statis HTTPS.
