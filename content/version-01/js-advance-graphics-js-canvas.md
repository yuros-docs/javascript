---
date: 2026-12-29T09:11:00+07:00
title: "HTML Canvas"
group: "web-api"
sorts: 3
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for HTML5 Canvas 2D plotting, covering scatter plots, line graphs, combined scatter and line charts, and Cartesian coordinate transformation."
---

## General
HTML Canvas (`<canvas>` dengan konteks `2d`) cocok digunakan untuk membuat *scatter plot*, *line graph*, maupun kombinasi keduanya. Karena koordinat bawaan kanvas bermula di kiri atas dengan sumbu Y mengarah ke bawah, pemanggilan `ctx.transform(1, 0, 0, -1, 0, canvas.height)` dipakai untuk membalik orientasi menjadi koordinat Kartesius.

Untuk soal latihan (*In a canvas plot, the dots are red and the line is black. Which line sets the color of the line?*), jawaban yang benar adalah `ctx.strokeStyle = "black";`.

## Attribute

| Atribut / Anggota | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `getContext("2d")` | Method | Mengambil konteks rendering 2D (`CanvasRenderingContext2D`) dari elemen `<canvas>`. |
| `ctx.transform(a, b, c, d, e, f)` | Method | Mengubah matriks transformasi; `(1, 0, 0, -1, 0, canvas.height)` membalik sumbu Y. |
| `ctx.fillStyle` | Property | Mengatur warna isian untuk bentuk yang diisi (`fill()`). |
| `ctx.strokeStyle` | Property | Mengatur warna garis tepi atau jalur (`stroke()`). |
| `ctx.beginPath()` | Method | Memulai jalur (*path*) baru agar terpisah dari gambar sebelumnya. |
| `ctx.ellipse(...)` | Method | Menggambar titik sebaran berbentuk elips/lingkaran pada koordinat `(x, y)`. |
| `ctx.moveTo(x, y)` / `ctx.lineTo(x, y)` | Method | Menentukan titik awal dan titik akhir segmen garis lurus. |
| `ctx.stroke()` | Method | Menggambar garis sesuai jalur aktif dan `strokeStyle`. |

## Example

### 1. Scatter Plot
Memetakan array `xArray` dan `yArray` sebagai titik merah pada kanvas.

```javascript
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");
ctx.transform(1, 0, 0, -1, 0, canvas.height);

const xArray = [50, 60, 70, 80, 90, 100, 110, 120, 130, 140, 150];
const yArray = [7, 8, 8, 9, 9, 9, 10, 11, 14, 14, 15];

ctx.fillStyle = "red";
for (let i = 0; i < xArray.length; i++) {
  let x = (xArray[i] * 400) / 150;
  let y = (yArray[i] * 400) / 15;
  ctx.beginPath();
  ctx.ellipse(x, y, 3, 3, 0, 0, Math.PI * 2);
  ctx.fill();
}
```

### 2. Line Graph
Menggambar garis linear menggunakan `slope`, `intercept`, dan `strokeStyle`.

```javascript
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");
ctx.transform(1, 0, 0, -1, 0, canvas.height);

let xMax = canvas.width;
let slope = 1.2;
let intercept = 70;

ctx.beginPath();
ctx.moveTo(0, intercept);
ctx.lineTo(xMax, f(xMax));
ctx.strokeStyle = "black";
ctx.stroke();

function f(x) {
  return x * slope + intercept;
}
```

### 3. Kombinasi Scatter Plot dan Line Graph
Menampilkan titik sebaran merah dan garis hitam dalam satu kanvas.

```javascript
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");
ctx.transform(1, 0, 0, -1, 0, canvas.height);

let xMax = canvas.width;
let yMax = canvas.height;
let slope = 1.2;
let intercept = 70;

const xArray = [50, 60, 70, 80, 90, 100, 110, 120, 130, 140, 150];
const yArray = [7, 8, 8, 9, 9, 9, 10, 11, 14, 14, 15];

ctx.fillStyle = "red";
for (let i = 0; i < xArray.length; i++) {
  let x = (xArray[i] * xMax) / 150;
  let y = (yArray[i] * yMax) / 15;
  ctx.beginPath();
  ctx.ellipse(x, y, 3, 3, 0, 0, Math.PI * 2);
  ctx.fill();
}

ctx.beginPath();
ctx.moveTo(0, intercept);
ctx.lineTo(xMax, f(xMax));
ctx.strokeStyle = "black";
ctx.stroke();

function f(x) {
  return x * slope + intercept;
}
```

### 4. Mengatur Ketebalan Garis dengan `lineWidth`
Menambah kejelasan garis tren pada grafik.

```javascript
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");
ctx.transform(1, 0, 0, -1, 0, canvas.height);

ctx.beginPath();
ctx.moveTo(0, 70);
ctx.lineTo(canvas.width, canvas.width * 1.2 + 70);
ctx.lineWidth = 2;
ctx.strokeStyle = "black";
ctx.stroke();
```

### 5. Menyimpan dan Memulihkan Transformasi untuk Label Teks
Mencegah teks terbalik setelah `ctx.transform()` digunakan.

```javascript
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

ctx.save();
ctx.transform(1, 0, 0, -1, 0, canvas.height);
ctx.beginPath();
ctx.moveTo(0, 70);
ctx.lineTo(canvas.width, canvas.width * 1.2 + 70);
ctx.strokeStyle = "black";
ctx.stroke();
ctx.restore();

ctx.fillStyle = "black";
ctx.font = "14px sans-serif";
ctx.fillText("Trend Line", 12, 24);
```

## Security and Privacy
Validasi data numerik dan label sebelum digambar ke `<canvas>`, serta hindari ekstraksi piksel (`getImageData()` atau `toDataURL()`) pada kanvas yang memuat sumber lintas *origin* tanpa izin CORS yang sesuai.

## Technical Summary
Rendering `<canvas>` bersifat *immediate-mode*; `transform()` mengubah matriks koordinat aktif untuk operasi setelahnya, sedangkan `beginPath()` memisahkan sub-jalur agar `fillStyle` dan `strokeStyle` bekerja terpisah.

## Spesifications
HTML Living Standard — The `canvas` Element & `CanvasRenderingContext2D` (`transform`, `fillStyle`, `strokeStyle`, `ellipse`, `moveTo`, `lineTo`, `stroke`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Mendukung konteks 2D dan transformasi matriks penuh. |
| Firefox / Safari | Didukung penuh | Perilaku `ellipse()`, `transform()`, dan `strokeStyle` konsisten. |
| Node.js / Non-DOM | Tidak tersedia | Memerlukan elemen `<canvas>` atau pustaka *shim* 2D. |

## Reference
- W3Schools. (n.d.). *HTML Canvas Graphics*. Retrieved December 29, 2026, from https://www.w3schools.com/graphics/canvas_intro.asp
- MDN Web Docs. (n.d.). *CanvasRenderingContext2D*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D
