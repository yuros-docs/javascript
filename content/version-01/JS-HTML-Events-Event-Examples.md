---
date: 2026-12-28T21:36:13+07:00
title: "JavaScript HTML Events Example"
group: "JavaScript"
sorts: 63
terms: "programing"
owner: hasan sabiq
description: "Regarding how HTML DOM Events work and are used to create interactive web pages with JavaScript."
---

## General

Dalam pengembangan webb menggunakan JavaScript, **HTML DOM Events** memungkinkan kode JavaScript untuk bereaksi terhadap berbagai kejadian (*event*) yang terjadi pada elemen HTML. Sebuah *event* dapat dipicu oleh tindakan pengguna maupun oleh aktivitas browser itu sendiri.

Beberapa contoh *event* yang umum terjadi dihalaman web meliputi:

* Pengguna mengklik tombol atau elemen menggunakan mouse.
* Halaman web selesai dimuat oleh browser.
* Sebuah gambar selesai dimuat.
* Kursor mouse diarahkan ke atas suatu elemen.
* Nilai pada kolom *input* berubah.
* Pengguna menekan tombol pada keyboard.
* Formulir HTML dikirimkan (*submit*).

Untuk menanggapi kejadian tersebut, kita dapat menuliskan kode JavaScript secara langsung di dalam atribut event HTML (misalnya `onclick="..."`), memanggil fungsi dari atribut tersebut, atau menetapkan *event handler* langsung melalui kode JavaScript menggunakan HTML DOM.

## Attribute

Berikut adalah beberapa atribut event HTML DOM yang sering digunakan:

* **`onclick`**: Dijalankan ketika pengguna mengklik sebuah elemen HTML.
* **`onload`**: Dijalankan ketika halaman web atau objek (seperti gambar) selesaih dimuat.
* **`onunload`**: Dijalankan ketika pengguna meninggalkan halaman web.
* **`onchange`**: Dijalankan ketika nilai pada elemen *input* atau *select* berubah dan kehilangan fokus.
* **`oninput`**: Dijalankan secara langsung setiap kali pengguna mengetik atau mengubah isi *input*.
* **`onmouseover`**: Dijalankan ketika kursor mouse bergerak masuk ke area elemen.
* **`onmouseout`**: Dijalankan ketika kursor mouse keluar dari area elemen.
* **`onmousedown` / `onmouseup`**: Dijalankan saat tombol mouse ditekan dan saat dilepaskan.

## Example

Berikut adalah 5 contoh kode HTML dan JavaScript sederhana yang berbeda untuk mengilustrasikan penggunaan HTML DOM Events:

### code snipet 1

Mengubah isi teks sebuah elemen judul ketika diklik menggunakan atribut `onclick`:

```html
<h2 onclick="this.innerHTML = 'Halo, teks berhasil diubah!'">
  Klik teks ini!
</h2>
```

### code snipet 2

Memanggil fungsi JavaScript terpisah saaat tombol diklik menggunakan `onclick`:

```html
<button onclick="tampilkanPesan()">Klik Saya</button>
<p id="hasil"></p>

<script>
function tampilkanPesan() {
  document.getElementById("hasil").innerHTML = "Tombol sudah diklik!";
}
</script>
```

### code snipet 3

Mengubah teks yang diketik pengguna menjadi huruf kapital secara outomatis menggunakan `onchange`:

```html
<label>Nama Lengkap:</label>
<input type="text" id="nama" onchange="ubahKapital()">

<script>
function ubahKapital() {
  let kolom = document.getElementById("nama");
  kolom.value = kolom.value.toUpperCase();
}
</script>
```

### code snipet 4

Mengubah warna teks saat kursor diarahkan ke atas elemen dan mengembalikannya saat kursor keluar (`onmouseover` dan `onmouseout`):

```html
<div
  onmouseover="this.style.color = 'blue'"
  onmouseout="this.style.color = 'black'">
  Arahkan kursor mouse ke sini!
</div>
```

### code snipet 5

Menetapkan *event* `onclick` secara langsung melalui JavaScript (HTML DOM) tanpa menulis atribut di tag HTML:

```html
<button id="tombolWaktu">Lihat Waktu</button>
<p id="infoWaktu"></p>

<script>
document.getElementById("tombolWaktu").onclick = function() {
  document.getElementById("infoWaktu").innerHTML = new Date().toLocaleTimeString();
};
</script>
```

## Security and Privacy

Dalam menggunakan HTML DOM Events, ada beberapa aspek kwamanan dan privasi yang perlu diperhatikan:

* **Hindari Inline Event Handlers:** Menuliskan JavaScript langsung di dalam atribut HTML (seperti `onclick="..."`) kurang disarankan pada aplikasi modern karena dapat mempermudah celah *Cross-Site Scripting* (XSS) serta bertentangan dengan kebijakan *Content Security Policy* (CSP) yang ketat. Gunakan `addEventListener()` sebagai praktik terbaik.
* **Validasi Input pada Event:** Data yang masuk dari event `onchange` atau `oninput` harus selalu disaring sebelum ditampilkan kembali menggunakan `innerHTML` (lebih aman gunakan `textContent` jika hanya menampilkan teks biasa).

## Technical Summary

Secara teknis, ketika sebuah *event* terjadi pada elemen DOM, browser akan membuat sebuah objek `Event` dan men girimkannya ke *event handler* yang terdaftar. Pemasangan event melalui properti DOM (seperti `element.onclick = fungsi`) memungkinkan pemisahan struktur HTML dan logika JavaScript, sehingga kode lebih rapi dan mudah dirawat.

## Spesifications

* **Teknologi:** HTML DOM Events & JavaScript
* **Topik:** Penanganan Kejadian Interaktif (*Event Handling*)
* **Standar:** W3C DOM Level 2 / Level 3 Events & WHATWG DOM Living Standard
* **Lingkungan Eksekusi:** Browser Web modern

## Compability

Berikut adalah tabel kompatibilitas HTML DOM Events pada berbagai broser utama:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Kompatibel Penuh | Mendukung seluruh atribut event dasar dan DOM Events modern. |
| **Mozilla Firefox** | Kompatibel Penuh | Mendukung penuh seluruh event mouse, keyboard, dan formulir. |
| **Apple Safari** | Kompatibel Penuh | Kompatibel dengan seluruh standar DOM Events di desktop dan iOS. |
| **Opera** | Kompatibel Penuh | Mendikung penuh standar event HTML DOM berbasis Chromium. |

## Reference

- W3Schools. (n.d.). *JavaScript HTML DOM events*. W3Schools. https://www.w3schools.com/js/js_htmldom_events.asp
