---
date: 2026-12-29T19:01:00+07:00
title: "JavaScript Project Event Listener"
group: "JavaScript"
sorts: 127
terms: "programing"
owner: "Annisa Salsabila"
description: "The use of addEventListener(), the separation of external JavaScript files, and the DOMContentLoaded event"
---  

## General
Proyek penghitung (*counter*) yang sebelumnya menggunakan atribut `onclick` di dalam HTML dikembangkan kembali dengan memanfaatkan **Event Listener** (`addEventListener()`).

Penggunaan `addEventListener()` memberikan beberapa kemudahan:
* Menjaga kode HTML dan JavaScript tetap terpisah.
* Memungkinkan penambahan beberapa *event* pada satu elemen HTML yang sama.
* Membuat penulisan kode menjadi lebih bersih dan rapi, terutama pada proyek berskala besar.

Selain penggunaan `addEventListener()`, materi ini juga membahas beberapa peningkatan struktur kode proyek, yaitu:
* Memindahkan kode JavaScript ke dalam file eksternal (pada contoh W3Schools menggunakan `counter.js`).
* Menggunakan `DOMContentLoaded` agar kode JavaScript hanya dijalankan setelah seluruh struktur HTML selesai dimuat.
* Menyusun kode dengan lebih rapi menggunakan fungsi-fungsi kecil dan variabel elemen DOM.
* Menambahkan umpan balik berupa pesan singkat saat data berhasil disimpan (*Saved!*) atau dimuat (*Loaded!*).

## Example
### Contoh 1
```html
<!DOCTYPE html>
<html>
<body>
  <h2 id="judul">Status: Nonaktif</h2>
  <button id="btnAktif">Aktifkan</button>
  <button id="btnNonaktif">Nonaktifkan</button>
  <p id="pesan"></p>

  <script src="status.js"></script>
</body>
</html>
```

### Contoh Menggunakan `DOMContentLoaded`
```javascript
document.addEventListener("DOMContentLoaded", function () {
  const judulEl = document.getElementById("judul");
  const pesanEl = document.getElementById("pesan");
  const btnAktif = document.getElementById("btnAktif");
  const btnNonaktif = document.getElementById("btnNonaktif");
});
```

### Contoh Menggunakan `addEventListener("click", namaFungsi)`
```javascript
btnAktif.addEventListener("click", aktifkanStatus);
btnNonaktif.addEventListener("click", nonaktifkanStatus);
```

### Contoh Menggunakan `setTimeout()`.
```javascript
function tampilkanPesan(teks) {
  pesanEl.innerHTML = teks;
  setTimeout(function () {
    pesanEl.innerHTML = "";
  }, 2000);
}
function perbaruiTampilan(status) {
  judulEl.innerHTML = "Status: " + status;
}
```

### Contoh Menggunakan `localStorage`
```javascript
function aktifkanStatus() {
  localStorage.setItem("status", "Aktif");
  perbaruiTampilan("Aktif");
  tampilkanPesan("Status disimpan!");
}
function nonaktifkanStatus() {
  localStorage.setItem("status", "Nonaktif");
  perbaruiTampilan("Nonaktif");
  tampilkanPesan("Status dinonaktifkan!");
}
```

## Technical Summary
1. Penempatan Tag `<script>`
   Tag `<script src="namafile.js"></script>` ditempatkan di bagian paling bawah dokumen, tepat sebelum tag penutup `</body>`, agar struktur HTML diproses lebih dahulu oleh browser.

2. Keunggulan File JavaScript Eksternal
   Memisahkan logika ke dalam file eksternal (seperti `counter.js`) membuat proyek menjadi:
   *  Lebih terorganisasi.
   * Memisahkan struktur (HTML) dan logika (JavaScript).
   * Lebih mudah dibaca dan digunakan kembali (*reusable*).
   * Lebih menyerupai praktik pengembangan proyek di dunia nyata.

3. Alasan Penggunaan `DOMContentLoaded`
   Saat menggunakan file JavaScript eksternal, ada kemungkinan browser memuat file skrip sebelum elemen HTML selesai siap. Oleh karena itu, kode dibungkus dengan:
   ```javascript
   document.addEventListener("DOMContentLoaded", function () {
   });
   ```
   Pola ini memastikan kode JavaScript baru dieksekusi setelah halaman selesai memuat dokumen HTML.

## Reference
* W3Schools. (n.d.). JavaScript Event Listener Project. https://www.w3schools.com/js/js_project_eventlistener.asp
