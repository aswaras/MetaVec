# Microstock Metadata Studio — PWA untuk Vercel

Isi folder ini siap deploy sebagai situs statis:
- index.html (aplikasi)
- manifest.webmanifest + icons/ (installable PWA)
- sw.js (offline app shell; panggilan API tidak di-cache)
- vercel.json (header cache untuk service worker & manifest)

## Deploy ke Vercel (pilih satu)
1. Drag & drop: buka vercel.com/new, seret folder ini (atau zip-nya), Deploy.
2. Git: push folder ini ke repo GitHub, lalu Import Project di Vercel. Framework Preset: Other, tanpa build command, output directory kosong/root.
3. CLI: `npm i -g vercel` lalu di folder ini jalankan `vercel --prod`.

## Install di HP
Buka URL hasil deploy di Chrome Android → tombol Install di aplikasi / menu ⋮ → Install app.
iPhone Safari: Share → Add to Home Screen.

Catatan: API key tersimpan di browser per alamat situs. Di domain Vercel baru, input key sekali lagi; setelah itu tetap tersimpan di revisi berikutnya selama domainnya sama.
