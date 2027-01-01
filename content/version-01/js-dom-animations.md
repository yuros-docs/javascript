---
date: 2026-12-28T12:35:00+07:00
title: "JavaScript HTML DOM Animation"
group: "JavaScript"
sorts: 56
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "Explanation of HTML DOM animation, including code examples and output"
---
## General
Animasi dibuat dengan mengubah style elemen secara bertahap memakai JavaScript.
Urutan kerja fungsi animasi lengkap:
1. Mengambil elemen `animate` lewat id.
2. Memulai penghitung posisi dari 0.
3. Membersihkan timer lama agar klik berulang tidak menumpuk timer.
4. Menjalankan fungsi `frame` setiap 5 milidetik.
5. Menambah posisi 1, lalu mengisikannya ke `top` dan `left` sehingga kotak bergerak diagonal.
6. Menghentikan timer saat posisi mencapai 350.
## Attribute
| Nama | Keterangan |
|---|---|
| `position: relative` | Dipasang pada container |
| `position: absolute` | Dipasang pada elemen yang bergerak |
| `top`, `left` | Mengatur posisi elemen |
| `setInterval()` | Menjalankan fungsi berulang |
| `clearInterval()` | Menghentikan timer |
## Example
Contoh dijalankan di Google Chrome (headless). Output berisi nilai yang dibaca dari halaman.
###  code snipet 1
**Halaman dasar**
Titik awal berupa judul dan sebuah `div` ber-id `animation`.
```html
<!DOCTYPE html>
<html>
<body>
<h1>Animasi Pertamaku</h1>
<div id="animation">Animasi akan di sini</div>
</body>
</html>
```
**Output:**
```text
Animasi Pertamaku | Animasi akan di sini
```
###  code snipet 2
**Container animasi**
Elemen yang bergerak (`animate`) diletakkan di dalam `container`.
```html
<!DOCTYPE html>
<html>
<body>
<div id="container">
  <div id="animate"></div>
</div>
</body>
</html>
```
**Output:**
```text
Induk dari #animate: container
```
###  code snipet 3
**Styling elemen**
Container memakai `position: relative` dan elemen yang bergerak memakai `position: absolute`.
```html
<!DOCTYPE html>
<html>
<style>
#container {
  width: 400px;
  height: 400px;
  position: relative;
  background: yellow;
}
#animate {
  width: 50px;
  height: 50px;
  position: absolute;
  background: red;
}
</style>
<body>
<div id="container">
  <div id="animate"></div>
</div>
</body>
</html>
```
**Output:**
```text
container: 400px x 400px, relative
animate: 50px x 50px, absolute
```
###  code snipet 4
**Kode animasi**
`setInterval()` mengubah posisi sedikit demi sedikit, lalu `clearInterval()` menghentikannya.
```html
<!DOCTYPE html>
<html>
<style>
#container {
  width: 400px;
  height: 400px;
  position: relative;
  background: yellow;
}
#animate {
  width: 50px;
  height: 50px;
  position: absolute;
  background: red;
}
</style>
<body>
<div id="container">
  <div id="animate"></div>
</div>
<script>
const kotak = document.getElementById("animate");
let pos = 0;
const id = setInterval(frame, 5);
function frame() {
  if (pos == 100) {
    clearInterval(id);
  } else {
    pos++;
    kotak.style.left = pos + "px";
  }
}
</script>
</body>
</html>
```
**Output:**
```text
left = 100px
```
###  code snipet 5
**Animasi lengkap**
Kotak bergerak diagonal saat tombol diklik.
```html
<!DOCTYPE html>
<html>
<style>
#container {
  width: 400px;
  height: 400px;
  position: relative;
  background: yellow;
}
#animate {
  width: 50px;
  height: 50px;
  position: absolute;
  background: red;
}
</style>
<body>
<button onclick="gerak()">Mulai</button>
<div id="container">
  <div id="animate"></div>
</div>
<script>
let id = null;
function gerak() {
  const kotak = document.getElementById("animate");
  let pos = 0;
  clearInterval(id);
  id = setInterval(frame, 5);
  function frame() {
    if (pos == 350) {
      clearInterval(id);
    } else {
      pos++;
      kotak.style.top = pos + "px";
      kotak.style.left = pos + "px";
    }
  }
}
</script>
</body>
</html>
```
**Output:**
```text
top = 350px, left = 350px
```
## Security and Privacy
Tidak dibahas di sumber.
## Technical Summary
- Interval kecil, misalnya 5 ms, membuat gerakan terlihat halus.
- Setiap pemanggilan membuat perubahan kecil pada posisi.
- Timer harus dihentikan saat kondisi selesai tercapai.
## Spesifications
| Item | Keterangan |
|---|---|
| Teknologi | HTML, CSS, JavaScript (DOM) |
| Dokumen spesifikasi | Tidak dibahas di sumber |
## Compability
| Teknologi | Informasi |
|---|---|
| Browser | Contoh diuji di Google Chrome |
| Teknologi lain | Tidak dibahas di sumber |
## Reference
- W3Schools. (n.d.). *JavaScript HTML DOM animation*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_htmldom_animate.asp
