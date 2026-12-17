---
title: "Membangun Blog Modern dengan Claymorphism"
description: "Menggabungkan Astro, Tailwind v4, claymorph-ui, dan GSAP tanpa mengorbankan kenyamanan membaca."
pubDate: 2026-12-17
tags: ["astro", "claymorphism", "design"]
---

Claymorphism terasa hidup ketika dipakai secara **selektif**. Tombol utama dan elemen fokus menggunakan material WebGL2 dari `claymorph-ui`, sementara daftar artikel memakai CSS *layered shadow* yang ringan.

## Prinsip Halaman Baca

Saat pengguna masuk ke halaman artikel seperti ini, permukaan kembali **flat** dengan kontras tinggi:

- Teks gelap solid di atas latar hangat (`#f6f3ee`)
- Lebar baris terjaga (`max-w-prose`)
- Tanpa animasi scroll-jacking yang mengganggu skimming

## Langkah Berikutnya

Tambahkan file `.md` baru di `src/content/blog/` dan Astro akan otomatis memvalidasi *frontmatter* serta membangun halaman statisnya.
