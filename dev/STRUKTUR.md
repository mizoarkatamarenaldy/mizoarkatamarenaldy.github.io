# Struktur

## Struktur teknis
- index.html: halaman pilih bahasa (3 kartu) + redirect otomatis sesuai bahasa browser
- 404.html: halaman 404 tiga bahasa (id, en, ja) tanpa JavaScript + tombol ke /?pilih
- _pages/: halaman per bahasa (/id/main/, /en/main/, /ja/main/)
- Kode bahasa yang dipakai: id, en, ja (bukan jp)
- Site title: "Main Page"
- Cara pakai include baru:
  `{% include youtube-embed.html id="..." title="..." %}`
  `{% include lazy-image.html src="..." alt="..." width="..." height="..." %}`
  `{% include portfolio-nav.html %}` (dipasang otomatis di _layouts/single.html)

## Aturan mapping
- 11 halaman portofolio dibagi menjadi 4 kategori sesuai Big Eleventh Skills:
  - Fokus Karier (terbuka saat dimuat): 4 halaman (Psikologi, HR, Data Science/Analyst, Linguistik Terapan & Multilingual).
  - Teknologi (tertutup saat dimuat): 2 halaman (AI Engineer, Developer).
  - Produk & Komunikasi (tertutup saat dimuat): 3 halaman (Desain & UI/UX, Literasi & Creative Writing, Entrepreneurship).
  - Beyond Work (tertutup saat dimuat): 2 halaman (Audio & Komposisi Musik, Ilustrasi & Seni Visual).
- Elemen buka-tutup dipakai di HOME saja. Pakai tag `<details>` (tanpa JavaScript).
  Kalau isinya Markdown, tambahkan `markdown="1"` di tag `<details>`.
- Konten paling mentok: embed video YouTube atau foto yang ditempel langsung.
- Slug URL tiap sub-halaman mengacu ke bagian "Slug URL" di bawah sebagai sumber yang berlaku.

## Slug URL
Sama di semua bahasa, huruf kecil, bahasa Inggris. `{lang}` = `id`, `en`, `ja`.
File di `_pages/` bernama `{lang}-{slug}.md`, `/` di slug diganti `-`
(contoh: `id-3e.md`, `id-portfolio-psychology.md`).

| Halaman | Slug |
|---|---|
| HOME | `/{lang}/main/` |
| 3E | `/{lang}/3e/` |
| About | `/{lang}/about/` |
| Contact | `/{lang}/contact/` |
| Fokus Karier: Psikologi | `/{lang}/portfolio/psychology/` |
| Fokus Karier: HR | `/{lang}/portfolio/hr/` |
| Fokus Karier: Data Science/Analyst | `/{lang}/portfolio/data/` |
| Fokus Karier: Linguistik Terapan & Multilingual | `/{lang}/portfolio/linguistics/` |
| Teknologi: AI Engineer | `/{lang}/portfolio/ai-engineer/` |
| Teknologi: Developer | `/{lang}/portfolio/developer/` |
| Produk & Komunikasi: Desain & UI/UX | `/{lang}/portfolio/design/` |
| Produk & Komunikasi: Literasi & Creative Writing | `/{lang}/portfolio/writing/` |
| Produk & Komunikasi: Entrepreneurship | `/{lang}/portfolio/entrepreneurship/` |
| Beyond Work: Audio & Komposisi Musik | `/{lang}/portfolio/music/` |
| Beyond Work: Ilustrasi & Seni Visual | `/{lang}/portfolio/illustration/` |
