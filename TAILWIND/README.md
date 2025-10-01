# Profil Instagram — Tailwind

## Deskripsi
Project ini adalah implementasi halaman **Profil Instagram** menggunakan **Tailwind** (utility-first).  
Fitur utama:  
- Header profil  
- Bio pengguna  
- Feed foto (12 gambar, responsif pada berbagai layar)  
- Tombol interaksi (Follow dan Edit Profile)  
- Footer sederhana  

Fokus utama pada penggunaan **utility classes** responsif (`sm:`, `md:`, `lg:`), grid/flex utilities, serta konsep **mobile-first**.  

---

## Struktur File
```
📁 PROFIL INSTAGRAM (T)
 ┣ 📜 index.html          # file utama
 ┣ 📁 assets/
 ┃ ┗ 📁 css/             # style tambahan
     ┗ 📜 custom.css
 ┃ ┗ 📁 img/             # folder untuk gambar (feed, profil, dll)
 ┗ 📜 README.md          # dokumentasi project
```

---

## Build & Run
1. Clone atau download project.  
2. Buka `index.html` langsung di browser (Tailwind via CDN) atau jalankan dengan **Live Server** di VSCode.  
3. Jika menggunakan build Tailwind (CLI atau PostCSS), jalankan build sesuai setup (`npm run build` / `npx tailwindcss`).  

---

## 📦 Dependensi
- **Tailwind** (CDN atau build lokal)  

---

## Pertanyaan README & Jawaban

### 1. Jelaskan keputusan grid-cols/gap di tiap breakpoint — kenapa begitu?
- **Default (mobile):** `grid-cols-1` agar setiap gambar tampil 1 per baris → mudah dibaca di layar kecil.  
- **Tablet (md):** `grid-cols-2` atau `grid-cols-3` supaya lebih efisien dan mirip feed Instagram.  
- **Desktop (lg):** `grid-cols-4` atau lebih karena layar lebar mendukung banyak kolom.  
- **Gap:** biasanya `gap-2` atau `gap-4` dipilih agar jarak antar foto tetap proporsional dan tidak terlalu rapat.  

---

### 2. Bagaimana kamu memanfaatkan utility responsive Tailwind untuk memecahkan masalah layout di mobile?
- Gunakan prefix **responsive utilities** (`sm:`, `md:`, `lg:`) untuk mengubah layout sesuai ukuran layar.  
  Contoh: `md:grid-cols-3 lg:grid-cols-4`.  
- Untuk tombol Follow/Edit Profile, bisa diposisikan ulang dengan `md:order-1` atau `sm:mt-2 md:mt-0` supaya tetap mudah diakses.  
- `w-full` dan `text-center` di mobile → memastikan tombol tetap terlihat, lalu berubah ke `w-auto` di layar besar.  

---

### 3. Jelaskan trade-off antara memakai banyak utility classes vs membuat component CSS tersendiri.
- **Utility classes:**  
  - ✅ Cepat dipakai, langsung terlihat efeknya.  
  - ✅ Konsisten dengan sistem mobile-first Tailwind.  
  - ❌ Bisa membuat HTML jadi panjang/berantakan (class soup).  

- **Component CSS tersendiri:**  
  - ✅ HTML lebih bersih dan mudah dibaca.  
  - ✅ Reusable, cocok untuk elemen berulang.  
  - ❌ Butuh file CSS tambahan, bertentangan dengan prinsip utility-first Tailwind (kecuali memang perlu).  

**Kesimpulan:** untuk latihan ini lebih baik pakai utility classes langsung, tapi untuk project besar, membuat komponen bisa lebih efisien.  

---
