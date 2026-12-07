# FIWA Chemistry Hub — Cloudflare

Situs statis (satu halaman) yang di-host di Cloudflare Workers Static Assets.
Isi: hub kimia asli + modul baru **Olimpiade Kimia (OSN & IChO)** di `#olimpiade`.

```
public/index.html   hub lengkap (termasuk modul Olimpiade)
public/_headers     header keamanan dan cache
wrangler.jsonc      konfigurasi Cloudflare
```

## Cara A — lewat terminal (disarankan)

Perlu Node.js 18+ dan akun Cloudflare gratis.

```bash
cd chemistryhubfiwa
npm install
npx wrangler login      # browser terbuka, setujui akses
npx wrangler deploy
```

Situs langsung aktif di `https://chemistryhubfiwa.<subdomain-anda>.workers.dev`.
Untuk memperbarui, ganti `public/index.html` lalu jalankan `npx wrangler deploy` lagi.

Uji di komputer sendiri sebelum terbit: `npx wrangler dev` → buka http://localhost:8787

## Cara B — tanpa terminal (dashboard)

1. Masuk ke dash.cloudflare.com → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Beri nama proyek `chemistryhubfiwa`, lalu seret folder `public/` ke kotak unggah.
3. Klik **Deploy**. Alamatnya: `https://chemistryhubfiwa.pages.dev`.

## Domain sendiri (opsional)

Dashboard → proyek → **Settings → Domains & Routes → Add** → misalnya `kimia.fiwa.sch.id`.
Domain harus sudah dikelola di Cloudflare (atau tambahkan CNAME sesuai petunjuk dashboard).

## Tautan langsung modul Olimpiade

- `/#olimpiade-jalur` — tahapan & jadwal OSN
- `/#olimpiade-topik` — peta topik per tingkat
- `/#olimpiade-bank` — 42 soal berpembahasan (filter tingkat/topik)
- `/#olimpiade-tryout` — tryout berwaktu, hasil bisa disalin untuk guru
- `/#olimpiade-data` — tetapan dan rumus

Progres murid tersimpan di perangkat masing-masing (localStorage), sama seperti bagian hub lainnya.
