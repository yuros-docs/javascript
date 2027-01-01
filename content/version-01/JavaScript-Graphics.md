---
date: 2026-12-29T02:14:00+07:00
title: "JavaScript Graphics"
group: "JavaScript"
sorts: 262
terms: "programming"
owner: "Lulu Nafisha Lauda"
description: "A complete guide on JavaScript Graphics, introducing HTML Canvas, SVG, and popular data visualization libraries like Chart.js, Plotly.js, and Google Charts."
---

## General

**JavaScript Graphics** merupakan teknik dan kumpulan pustaka (*library*) yang digunakan untuk membuat serta menampilkan berbagai tampilan visual di halaman web, seperti gambar, grafik, diagram, dan animasi. Semua elemen tersebut dapat dibuat atau diatur secara dinamis menggunakan JavaScript. Untuk membuat grafis, JavaScript dapat memanfaatkan **HTML Canvas** yang berbasis piksel, **SVG** yang berbasis vektor, serta pustaka tambahan seperti **Chart.js**, **Plotly.js**, **Google Charts**, dan **D3.js** untuk membuat grafik data interaktif.

## Attribute

Berikut beberapa teknologi dan pustaka yang sering digunakan dalam JavaScript Graphics:

1. **HTML Canvas (`<canvas>`)**  
   Digunakan sebagai area untuk menggambar grafis berbasis piksel (*raster*) dengan bantuan JavaScript. Canvas dapat menggunakan konteks 2D maupun WebGL untuk tampilan 3D. Teknologi ini cocok digunakan untuk membuat game, animasi yang membutuhkan performa tinggi, dan mengolah gambar.

2. **SVG (*Scalable Vector Graphics*)**  
   Merupakan format grafis berbasis vektor yang menggunakan elemen XML/HTML. Karena berbasis vektor, gambar SVG tetap terlihat tajam ketika diperbesar. Elemen di dalamnya juga bisa diatur melalui DOM API.

3. **Pustaka Visualisasi Data (*Charting Libraries*)**  
   Pustaka seperti **Chart.js**, **Plotly.js**, **Google Charts**, dan **D3.js** membantu developer membuat berbagai jenis grafik, mulai dari diagram batang, garis, dan lingkaran hingga visualisasi data ilmiah. Dengan pustaka tersebut, pembuatan sumbu dan skala grafik tidak perlu dilakukan secara manual.

## Example

Di bawah ini terdapat lima contoh kode yang menunjukkan penggunaan JavaScript Graphics dengan HTML Canvas 2D dan Chart.js, beserta output yang dihasilkan:

### code snipet 1

Membuat persegi panjang berwarna merah pada HTML Canvas untuk menandai area yang dianggap terlarang:

```javascript
// Asumsi HTML: <canvas id="mapCanvas" width="200" height="100"></canvas>
const canvas = document.getElementById("mapCanvas");
const ctx = canvas.getContext("2d");

ctx.fillStyle = "red";
ctx.fillRect(20, 20, 100, 50);
console.log("Kotak area terlarang berhasil digambar.");
```

**Output:**
```text
Kotak area terlarang berhasil digambar.
```

### code snipet 2

Menggambar garis lurus pada Canvas yang dapat digunakan untuk menunjukkan rute patroli agen:

```javascript
const canvas = document.getElementById("mapCanvas");
const ctx = canvas.getContext("2d");

ctx.beginPath();
ctx.moveTo(0, 0);
ctx.lineTo(150, 75);
ctx.stroke();
console.log("Garis rute patroli berhasil digambar.");
```

**Output:**
```text
Garis rute patroli berhasil digambar.
```

### code snipet 3

Membuat bentuk lingkaran, misalnya untuk menggambarkan radar anomali, dengan menggunakan metode `arc()` pada Canvas:

```javascript
const canvas = document.getElementById("mapCanvas");
const ctx = canvas.getContext("2d");

ctx.beginPath();
ctx.arc(95, 50, 40, 0, 2 * Math.PI);
ctx.stroke();
console.log("Lingkaran radar anomali berhasil digambar.");
```

**Output:**
```text
Lingkaran radar anomali berhasil digambar.
```

### code snipet 4

Menambahkan tulisan secara langsung pada area kanvas menggunakan metode `fillText()`:

```javascript
const canvas = document.getElementById("mapCanvas");
const ctx = canvas.getContext("2d");

ctx.font = "16px Arial";
ctx.fillStyle = "black";
ctx.fillText("Daydream Inc.", 10, 50);
console.log("Teks Daydream Inc. ditambahkan ke kanvas.");
```

**Output:**
```text
Teks Daydream Inc. ditambahkan ke kanvas.
```

### code snipet 5

Menyusun konfigurasi dasar diagram batang dengan konsep **Chart.js** untuk menampilkan jumlah misi yang telah diselesaikan oleh setiap tim:

```javascript
const chartData = {
  type: "bar",
  data: {
    labels: ["Hyunmoo Team 1", "Hyunmoo Team 2", "Hyunmoo Team 3"],
    datasets: [{
      label: "Misi Selesai",
      data: [12, 8, 5]
    }]
  }
};
console.log(chartData.data.labels[0] + ": " + chartData.data.datasets[0].data[0]);
```

**Output:**
```text
Hyunmoo Team 1: 12
```

## Security and Privacy

Jika menggunakan pustaka visualisasi data dari sumber eksternal, seperti Chart.js atau Google Charts melalui CDN, pastikan pustaka tersebut diambil dari sumber resmi. Gunakan juga *Subresource Integrity* (SRI) untuk membantu mencegah masuknya skrip berbahaya. Selain itu, data yang ditampilkan pada label grafik maupun elemen SVG perlu disanitasi terlebih dahulu agar tidak menimbulkan celah keamanan *Cross-Site Scripting* (XSS).

## Technical Summary

Di browser, `<canvas>` menggunakan cara kerja *immediate mode*. Artinya, gambar langsung dibuat pada buffer memori dalam bentuk piksel, tanpa menyimpan setiap bentuk sebagai objek tersendiri di dalam pohon DOM. Berbeda dengan Canvas, SVG menggunakan *retained mode*. Setiap bentuk pada SVG disimpan sebagai node DOM terpisah, sehingga masing-masing elemen dapat diberi *event listener* dan diatur tampilannya menggunakan CSS.

## Spesifications

| Teknologi / Pustaka | Berbasis | Keunggulan Utama |
| :--- | :--- | :--- |
| HTML Canvas (`<canvas>`) | Raster (Piksel) | Performa tinggi untuk animasi dan game 2D/3D |
| SVG | Vektor | Tajam di segala ukuran layar dan mendukung DOM API |
| Chart.js | Canvas | Ringan, responsif, dan mudah untuk diagram standar |
| Plotly.js | SVG / WebGL | Cocok untuk grafik ilmiah dan statistik interaktif |
| Google Charts | SVG / HTML5 | Terintegrasi baik dengan ekosistem Google |

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| HTML Canvas 2D | Didukung | Didukung | Didukung | Didukung | Tidak (khusus Browser) |
| SVG | Didukung | Didukung | Didukung | Didukung | Tidak (khusus Browser) |
| Chart.js / Plotly.js | Didukung | Didukung | Didukung | Didukung | Tidak (khusus Browser) |

## Reference

- W3Schools. (n.d.). *JavaScript Graphics*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_graphics.asp
- MDN Web Docs. (n.d.). *Canvas API*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API
