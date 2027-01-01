---
date: 2026-12-28
title: "JavaScript Graphics Code Challenge"
group: "JavaScript"
sorts: 7
terms: "programming"
owner: "Firsya Faridah"
description: "A coding exercise on drawing graphics with JavaScript and HTML Canvas."
---

## General

Grafik di JavaScript dipakai untuk menampilkan gambar atau data secara visual. Pilihannya antara lain HTML Canvas serta library seperti Plotly, Chart.js, Google Chart, dan D3.js. Tantangan ini menguji pemahaman lewat latihan kode singkat.

### Contoh kode jawaban (buatan sendiri)

Semua kode pada dokumen ini memakai elemen berikut:

```html
<canvas id="kanvas" width="300" height="200"></canvas>
```

#### Menggambar persegi panjang

```javascript
const ctx = document.getElementById("kanvas").getContext("2d");
ctx.fillStyle = "blue";
ctx.fillRect(20, 20, 150, 100);
```

Hasil: persegi panjang biru berukuran 150 x 100 piksel.

## Attribute

- Elemen: `<canvas>`
- Konteks gambar: `2d`
- Titik (0, 0) berada di pojok kiri atas
- Tingkat materi: pemula

## Example

Jalankan setiap potongan kode secara terpisah.

### Code snippet 1: Garis

```javascript
const ctx = document.getElementById("kanvas").getContext("2d");
ctx.beginPath();
ctx.moveTo(20, 20);
ctx.lineTo(250, 150);
ctx.stroke();
```

Hasil: garis miring dari kiri atas ke kanan bawah.

### Code snippet 2: Lingkaran

```javascript
const ctx = document.getElementById("kanvas").getContext("2d");
ctx.beginPath();
ctx.arc(150, 100, 60, 0, 2 * Math.PI);
ctx.fillStyle = "orange";
ctx.fill();
```

Hasil: lingkaran oranye di tengah kanvas.

### Code snippet 3: Teks

```javascript
const ctx = document.getElementById("kanvas").getContext("2d");
ctx.font = "24px Arial";
ctx.fillText("Halo Canvas", 80, 100);
```

Hasil: tulisan "Halo Canvas" di kanvas.

### Code snippet 4: Segitiga

```javascript
const ctx = document.getElementById("kanvas").getContext("2d");
ctx.beginPath();
ctx.moveTo(150, 30);
ctx.lineTo(230, 160);
ctx.lineTo(70, 160);
ctx.closePath();
ctx.stroke();
```

Hasil: garis luar sebuah segitiga.

### Code snippet 5: Diagram batang

```javascript
const ctx = document.getElementById("kanvas").getContext("2d");
const nilai = [60, 120, 90];
ctx.fillStyle = "green";
nilai.forEach(function (tinggi, i) {
  ctx.fillRect(40 + i * 80, 180 - tinggi, 50, tinggi);
});
```

Hasil: tiga batang hijau dengan tinggi berbeda.

## Security and Privacy

Menggambar bentuk sederhana tidak berdampak khusus. Jika grafik menampilkan data pribadi, tampilkan hanya yang diperlukan.

## Technical Summary

- Canvas menggambar berbasis piksel.
- `beginPath()` memulai jalur baru.
- `fill()` mengisi bentuk, `stroke()` menggambar garis luarnya.

## Spesifications

Elemen `<canvas>` diatur dalam HTML Standard.

## Compability

- **Chrome, Edge**: Didukung
- **Firefox**: Didukung
- **Safari**: Didukung
- **Node.js**: Tidak didukung tanpa library tambahan

## Reference

- W3Schools. (n.d.). *JavaScript graphics code challenge*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_challenges_graphics.asp