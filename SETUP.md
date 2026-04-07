# KawanBantu Web — Setup Guide

## Cara Menjalankan Lokal

```bash
# 1. Masuk ke folder project
cd kawanbantu-web

# 2. Install dependencies
npm install

# 3. Jalankan dev server
npm run dev

# Buka di browser: http://localhost:5173
```

## Deploy ke Vercel

```bash
npm run build
# Lalu connect repo ke Vercel — akan auto-detect SvelteKit
```

---

## Checklist Penggantian Gambar

Cari semua komentar `<!-- REPLACE:` di dalam file untuk menemukan placeholder gambar.
Ganti dengan file asli setelah build berjalan.

### Gambar yang perlu diganti (per halaman):

**Beranda (+page.svelte)**
- Hero background — NGO team photo, warm/natural
- Hero right — fundraiser smiling at laptop
- Bento grid — Dashboard screenshot
- BantuAds result screenshot
- BantuConsulting team photo
- Testimonial photos (3 NGO leaders)
- NGO partner logos (6 logos)
- How-it-works screenshots (3 steps)
- Final CTA background

**Layanan (layanan/+page.svelte)**
- Platform dashboard screenshot
- BantuAds campaign results
- Consulting team photo
- Masterclass thumbnail
- Events photo
- Community background

**Tentang Kami (tentang-kami/+page.svelte)**
- Team group photo
- Mission background
- 6 individual team member headshots (Dean, Ryan, Ansari, Syifa, Fara, Sekar)
- CTA section photo

**Pricing (pricing/+page.svelte)**
- No images to replace (design is text/data-focused)

---

## Logo

Logo saat ini menggunakan Imgur CDN:
```
https://i.imgur.com/yDFBJHJ.png
```

Untuk production, download dari Google Drive (folder: Digital Marketing > Logo > Main)
dan host di `/static/logo.png`, lalu update Navbar.svelte dan Footer.svelte.

---

## Warna Brand

| Nama    | Hex       | Penggunaan |
|---------|-----------|------------|
| Teal    | `#2A9E99` | Primary, CTA, accent |
| Purple  | `#8A59B3` | Secondary, gradient end |
| Cream   | `#F7F2EA` | Light backgrounds |
| Navy    | `#2B2033` | Dark backgrounds, hero |

---

## Links Penting (sudah terpasang di kode)

- Demo booking: `https://kawanbantu.fillout.com/demo`
- Assessment: `https://kawanbantu-assessment-ud2w.vercel.app/`
- Masterclass: `https://clicky.id/kawanbantu/kbtcourse`
- Instagram: `https://instagram.com/kawanbantu`
