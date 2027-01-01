---
date: 2026-12-27T10:00:00+07:00
title: "HTML First: CSS sebagai Pengganti JavaScript"
group: "JavaScript"
sorts: 72
terms: "programming"
owner: "nayla-farah-nursetyowati"
description: "Memakai CSS untuk efek visual, tata letak, dan interaksi sederhana tanpa JavaScript."
---

## General

Dalam pendekatan **HTML-first**, CSS sering menjadi langkah kedua setelah HTML. Banyak efek visual dapat dibuat dengan CSS saja, sehingga JavaScript tidak diperlukan. Jika masalahnya bersifat visual, cobalah CSS terlebih dahulu.

## Attribute

| Fitur | Fungsi | Contoh |
| --- | --- | --- |
| `:hover` | Mengubah elemen saat kursor di atasnya | snipet 1 |
| `transition` | Menghaluskan perubahan | snipet 2 |
| `display` + selector | Menampilkan dan menyembunyikan isi | snipet 3 |
| `@media` | Mengatur tata letak menurut ukuran layar | snipet 4 |
| `animation` + `@keyframes` | Membuat gerakan berulang | snipet 5 |
| `:checked` | Perubahan status sederhana | snipet 6 |

## Example

Output diperoleh dengan menjalankan setiap contoh di Chromium (headless) lalu membaca nilai CSS yang diterapkan browser.

### code snippet 1

**Hover Effects**

Selector `:hover` mengubah tampilan elemen ketika kursor berada di atasnya.

```html
<style>
  button { background-color: #dddddd; }
  button:hover { background-color: #059862; }
</style>

<button>Arahkan Kursor</button>
```

Output:

```text
Sebelum hover : rgb(221, 221, 221)
Saat hover    : rgb(5, 152, 98)
```

### code snippet 2

**Transitions**

`transition` membuat perubahan nilai CSS berlangsung halus, bukan seketika.

```html
<style>
  .box {
    width: 100px;
    height: 100px;
    background-color: #04AA6D;
    transition: width 0.5s;
  }
  .box:hover { width: 200px; }
</style>

<div class="box"></div>
```

Output:

```text
Awal            : 100px
Hover 0,25 detik: di antara 100px dan 200px = true
Setelah selesai : 200px
```

### code snippet 3

**Show and Hide Content**

Selector CSS dapat menyembunyikan dan menampilkan isi, misalnya pada menu dropdown sederhana.

```html
<style>
  .menu-content { display: none; }
  .menu:hover .menu-content,
  .menu:focus-within .menu-content { display: block; }
</style>

<div class="menu" tabindex="0">
  Menu
  <div class="menu-content">
    <a href="#">Link 1</a>
    <a href="#">Link 2</a>
  </div>
</div>
```

Output:

```text
Sebelum hover : display = none
Saat hover    : display = block
```

### code snippet 4

**Responsive Layouts**

Media query menyesuaikan tata letak dengan lebar layar tanpa JavaScript.

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  .container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 16px;
  }
  @media (max-width: 600px) {
    .container { grid-template-columns: 1fr; }
  }
</style>

<div class="container">
  <div>Satu</div>
  <div>Dua</div>
  <div>Tiga</div>
</div>
```

Output:

```text
Lebar 900px : 3 kolom
Lebar 400px : 1 kolom
```

### code snippet 5

**CSS Animations**

`@keyframes` bersama properti `animation` menghasilkan gerakan yang berulang.

```html
<style>
  .spinner {
    width: 40px;
    height: 40px;
    border: 6px solid #ddd;
    border-top: 6px solid #04AA6D;
    border-radius: 50%;
    animation: spin 1s linear infinite;
  }
  @keyframes spin {
    to { transform: rotate(360deg); }
  }
</style>

<div class="spinner"></div>
```

Output:

```text
Nama animasi      : spin
Durasi            : 1s
Pengulangan       : infinite
Posisi berubah    : true
```

### code snippet 6

**When CSS Is Enough**

CSS cukup untuk perubahan visual, termasuk status sederhana seperti centang. Gunakan JavaScript bila butuh logika, pengolahan data, penyimpanan, atau komunikasi dengan server.

```html
<style>
  .info { display: none; }
  #cek:checked ~ .info { display: block; }
</style>

<input type="checkbox" id="cek">
<label for="cek">Tampilkan info</label>
<p class="info">Halo!</p>
```

Output:

```text
Belum dicentang : display = none
Dicentang       : display = block
```

## Security and Privacy

- CSS bukan alat keamanan. Elemen dengan `display: none` masih ada di HTML dan dapat dibaca pengguna, jadi jangan menaruh data rahasia di sana.
- Hati-hati memuat stylesheet dari pihak ketiga. CSS dapat memanggil URL luar (misalnya lewat `url()`), sehingga server tersebut dapat menerima data seperti alamat IP pengunjung.
- Pertimbangkan Content Security Policy (`style-src`) untuk membatasi sumber CSS.

## Technical Summary

- `:hover` tidak dapat diandalkan di layar sentuh. Sediakan alternatif seperti `:focus-within` (snipet 3).
- `display` tidak dianimasikan secara halus dengan transisi biasa. Untuk efek halus, `opacity` dan `visibility` lebih mudah dipakai.
- Untuk pengguna yang sensitif terhadap gerakan, gunakan `@media (prefers-reduced-motion: reduce)` untuk mematikan animasi.
- Animasi `transform` dan `opacity` umumnya lebih ringan daripada animasi `width`.
- Menu yang perlu status buka/tutup untuk pembaca layar sebaiknya memakai `<details>` atau tombol dengan JavaScript.

## Spesifications

| Teknologi | Spesifikasi W3C |
| --- | --- |
| `:hover`, `:checked`, `:focus-within` | Selectors Level 4 |
| Transition | CSS Transitions |
| Animation | CSS Animations Level 1 |
| Media query | Media Queries |
| Grid | CSS Grid Layout |

Lingkungan uji: Chromium 159.0.8154.112.

## Compability

| Fitur | Chrome/Edge | Firefox | Safari | Catatan |
| --- | --- | --- | --- | --- |
| `:hover` | Ya | Ya | Ya | Terbatas di layar sentuh |
| Transition dan Animation | Ya | Ya | Ya | Didukung browser modern |
| Grid | Ya | Ya | Ya | Tidak penuh di Internet Explorer |
| Media query | Ya | Ya | Ya | Butuh meta viewport di ponsel |
| `:focus-within` | Ya | Ya | Ya | Tidak ada di Internet Explorer |

| Teknologi lain | Cara pakai |
| --- | --- |
| React / Vue / Angular | CSS yang sama dapat dipakai pada komponen |
| Template sisi server (PHP, Django, dll.) | Disisipkan lewat `<style>` atau file `.css` |
| Email HTML | Dukungan bervariasi antar klien email, perlu diuji |

## Reference

- Mozilla. (n.d.). *CSS: Cascading Style Sheets*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/CSS
- W3Schools. (n.d.). *CSS instead of JavaScript*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_htmlfirst_css.asp
- World Wide Web Consortium. (n.d.). *CSS current work*. Retrieved December 28, 2026, from https://www.w3.org/Style/CSS/current-work.html
