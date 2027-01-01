---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Introduction"
group: "JavaScript"
sorts: 82
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "Introduction to JavaScript for modifying HTML content, attributes, and appearance"
---
## General
JavaScript adalah bahasa pemrograman untuk web. Bahasa ini dapat menghitung, mengolah, dan memvalidasi data, serta mengubah HTML dan CSS. Halaman W3Schools menunjukkan lima kemampuan: mengubah isi elemen, mengubah atribut, mengubah gaya, menyembunyikan elemen, dan menampilkannya lagi.

JavaScript berbeda dengan Java. JavaScript diciptakan Brendan Eich pada 1995 dan menjadi standar ECMA pada 1997, dengan nama resmi ECMAScript.
## Attribute
| Atribut | Fungsi |
|---|---|
| `getElementById()` | Mencari elemen berdasarkan id |
| `innerHTML` | Mengubah isi elemen |
| `src` | Menentukan sumber gambar |
| `style.fontSize` | Mengatur ukuran huruf |
| `style.display` | Menyembunyikan atau menampilkan elemen |
## Example
### code snippet 1: Mengubah isi HTML
Teks di dalam elemen diganti. Teks JavaScript boleh memakai kutip ganda atau kutip tunggal.
```html
<p id="demo">Teks lama</p>
<script>
  document.getElementById("demo").innerHTML = "Selamat datang di perpustakaan";
</script>
```
Output:
```text
Selamat datang di perpustakaan
```
### code snippet 2: Mengubah atribut
Atribut `src` diganti sehingga gambar yang tampil berubah. Siapkan `tutup.jpg` dan `buka.jpg` di folder yang sama.
```html
<img id="buku" src="tutup.jpg" alt="Buku">
<script>
  document.getElementById("buku").src = "buka.jpg";
</script>
```
Output: gambar yang tampil adalah `buka.jpg`.
### code snippet 3: Mengubah gaya
Ukuran huruf diperbesar lewat properti `style`.
```html
<p id="judul">Katalog Buku</p>
<script>
  document.getElementById("judul").style.fontSize = "35px";
</script>
```
Output: tulisan "Katalog Buku" tampil berukuran 35px.
### code snippet 4: Menyembunyikan elemen
Nilai `none` membuat elemen tidak terlihat.
```html
<p>Daftar pinjaman</p>
<p id="catatan">Catatan petugas</p>
<script>
  document.getElementById("catatan").style.display = "none";
</script>
```
Output:
```text
Daftar pinjaman
```
### code snippet 5: Menampilkan elemen
Elemen yang tersembunyi dimunculkan dengan nilai `block`.
```html
<p id="info" style="display:none">Buku tersedia</p>
<script>
  document.getElementById("info").style.display = "block";
</script>
```
Output:
```text
Buku tersedia
```
## Security and Privacy
Kode JavaScript di browser dapat dilihat pengguna, jadi jangan menaruh kata sandi di dalamnya. Hindari memasukkan masukan pengguna lewat `innerHTML`, karena berisiko XSS. Gunakan `textContent` untuk teks biasa.
## Technical Summary
JavaScript mengakses elemen halaman melalui DOM.
## Spesifications
Standar resminya adalah ECMA-262 (ECMAScript).
## Compability
| Teknologi | Keterangan |
|---|---|
| HTML | Mengubah isi dan atribut |
| CSS | Mengubah gaya |
| Browser modern | Menjalankan JavaScript |
| Node.js | Menjalankan JavaScript di luar browser |
## Reference
- W3Schools. (n.d.). *JavaScript introduction*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_intro.asp
