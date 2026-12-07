
# TUGAS MANDIRI 1 — PERBANDINGAN CSS

**Nama:** Nur Hidayah Titiani  
**NIM:** 2024520065

## 1. Perbandingan Pendekatan CSS

Dalam pembuatan tampilan website, terdapat beberapa pendekatan untuk mengatur desain menggunakan CSS.

**CSS Tradisional**

CSS tradisional menggunakan file CSS terpisah atau tag style untuk mengatur tampilan elemen HTML. Pengembang membuat nama class sendiri, kemudian menentukan properti seperti warna, ukuran, jarak, dan posisi.

Contoh:

```css
.card {
  background: white;
  padding: 20px;
  border-radius: 12px;
}
```

**Utility-First CSS**

Utility-First CSS menggunakan class kecil yang masing-masing memiliki fungsi tertentu. Contohnya mengatur warna, ukuran teks, padding, margin, dan sebagainya.

Contoh:

```html
<div class="bg-white p-5 rounded-xl">
  Kartu Biodata
</div>
```

## 2. Perbedaan Keduanya

CSS tradisional memberikan kebebasan dalam membuat nama class dan mengatur desain sesuai kebutuhan. Namun, pengembang perlu menulis aturan CSS sendiri.

Utility-First CSS memungkinkan pengembang mengatur tampilan langsung melalui class pada HTML. Pendekatan ini dapat mempercepat proses styling, tetapi HTML bisa memiliki banyak class.

## 3. Kesimpulan

Menurut saya, kedua pendekatan memiliki kelebihan masing-masing. CSS tradisional cocok untuk pengembang yang ingin mengatur desain secara terstruktur dan bebas. Sementara itu, Utility-First CSS cocok untuk pengembangan antarmuka dengan proses styling yang cepat dan konsisten.
