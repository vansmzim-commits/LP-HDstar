# Landing page HD Star Course

Halaman HD Star Course (Kids Class & Teens Class): **https://hdstar.pilarmas.online/LP**

Halaman statis di folder `HDStar/` (HTML + gambar WebP, tanpa build dan backend).

- Tombol "Daftar" → formulir https://daftarsiswahd.pilarmas.online/
- Tombol WhatsApp → admin HD Star (0811-9782-025)
- Nomor WA, link formulir, dan Instagram diatur di blok `GANTI DI SINI` di bagian bawah `HDStar/index.html`.
- Jadwal dan biaya ada di bagian `#biaya` di `HDStar/index.html`.

```
HDStar/
  index.html   halaman utama
  *.webp       foto dan logo
  favicon.png  ikon tab
  og.jpg       gambar pratinjau saat link dibagikan
```

## Cara terpasang di VPS (202.134.242.165)

- Kode: `/var/www/hdstar-lp` (clone repo ini).
- Web server: **Caddy** (`/etc/caddy/Caddyfile`), yang juga melayani aplikasi lain. Di blok `hdstar.pilarmas.online` yang sudah ada, sebelum `reverse_proxy 127.0.0.1:3300`:

```caddy
hdstar.pilarmas.online {
        redir /LP /LP/ 308
        handle_path /LP/* {
                root * /var/www/hdstar-lp/HDStar
                file_server
        }
        # ... konfigurasi lama (encode, request_body, reverse_proxy 127.0.0.1:3300) tetap
}
```

Hanya `/LP` yang dilayani dari folder ini; path lain tetap ke hdstar-app (port 3300). Backup sebelum perubahan: `/etc/caddy/Caddyfile.bak-hdstar-lp`.

## Update halaman

```bash
git -C /var/www/hdstar-lp pull
```

Tidak perlu reload Caddy untuk perubahan isi halaman.
