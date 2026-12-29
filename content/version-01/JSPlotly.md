---
date: 2026-12-27T09:00:00+07:00
title: "JS Plotly"
group: "JavaScript"
sorts: "263"
terms: "programing"
owner: "Divania Choirunnisa"
description: "documentation about Plotly.js for visualizing data using charts"
---

## General
`Plotly.js` merupakan library JavaScript untuk membuat berbagai jenis grafik dan menyediakan lebih dari 40 jenis grafik, diantaranya:
- Grafik batang (Horizontal dan Vertikal)
- Grafik Pie dan Donat
- Grafik Garis
- Grafik Pencar(Scatter) dan Gelembung(Bubble)
- Grafik persamaan matematika
- Grafik 3D
- Grafik statistik
- Peta SVG
- dan lain-lain.
`Plotly.js` gratis dan *open-source* di bawah lisensi MIT. Tidak berbayar untuk penginstallan dan penggunaan. Sumber kode, melaporkan masalah, serta ikut berkontribusi bisa dilakukan di GitHub.
### Grafik Batang
![Grafik Batang](https://i.imgur.com/11bkEX9.png)

**Sumber Kode:**
```
const xArray = ["Italy","France","Spain","USA","Argentina"];
const yArray = [55, 49, 44, 24, 15];

const data = [{
  x: xArray,
  y: yArray,
  type: "bar",
  orientation:"v",
  marker: {color:"rgba(0,0,255,0.6)"}
}];

const layout = {title:{text:"World Wide Wine Production"}};

Plotly.newPlot("myPlot", data, layout);
```
### Grafik Batang Horizontal
![Grafik Batang Horizontal](https://i.imgur.com/MwQaFJn.png)

**Sumber Kode:**
```
const xArray = [55, 49, 44, 24, 15];
const yArray = ["Italy","France","Spain","USA","Argentina"];

const data = [{
  x: xArray,
  y: yArray,
  type: "bar",
  orientation: "h",
  marker: {color:"rgba(255,0,0,0.6)"}
}];

const layout = {title:{text:"World Wide Wine Production"}};

Plotly.newPlot("myPlot", data, layout);
```
### Grafik Pie
![Grafik Pie](https://i.imgur.com/nISL2RG.png)
Untuk menampilkan Grafik Pie, bukan Grafik Batang. Caranya yaitu, ubah **x** dan **y** menjadi **labels** dan **values**, lalu ubah type nya menjadi **pie**.  
**Sumber Kode:**
```
const data = [{
  labels: xArray,
  values: yArray,
  type: "pie"
}];
```
### Grafik Donat
![Grafik Donat](https://i.imgur.com/7cRee6S.png)
Untuk menampilkan Grafik Donat alih-alih Grafik Pie, tambahkan **hole** sebelum **type**.  
**Sumber Kode:**
```
const data = [{
  labels: xArray,
  values: yArray,
  hole: .4,
  type: "pie"
}];
```
### Persamaan
![Grafik Persamaan](https://i.imgur.com/eE3UmWz.png)
**Sumber Kode:**
```
let exp = "Math.sin(x)";

// Generate values
const xValues = [];
const yValues = [];
for (let x = 0; x <= 10; x += 0.1) {
  xValues.push(x);
  yValues.push(eval(exp));
}

// Display using Plotly
const data = [{x:xValues, y:yValues, mode:"lines"}];
const layout = {title: {text: "y = " + exp}};
Plotly.newPlot("myPlot", data, layout);
```
![Grafik Persamaan](https://i.imgur.com/NNsap03.png)
Untuk mengubah Grafik menjadi Grafik Pencar, ubah **mode** menjadi "markers".
**Sumber Kode:**
```
// Display using Plotly
const data = [{x:xValues, y:yValues, mode:"markers"}];
const layout = {title: {text: "y = " + exp}};
Plotly.newPlot("myPlot", data, layout);
```
### Grafik Pencar atau Sebar
![Grafik Pencar](https://i.imgur.com/GLaL0b3.png)
**Sumber Kode:**
```
const xArray = [50,60,70,80,90,100,110,120,130,140,150];
const yArray = [7,8,8,9,9,9,10,11,14,14,15];

// Define Data
const data = [{
  x: xArray,
  y: yArray,
  mode:"markers",
  type:"scatter"
}];

// Define Layout
const layout = {
  xaxis: {range: [40, 160], title: {text: "Square Meters"}},
  yaxis: {range: [5, 16], title: {text: "Price in Millions"}},
  title: {text: "House Prices vs. Size"}
};

Plotly.newPlot("myPlot", data, layout);
```
### Grafik Garis
![Grafik Garis](https://i.imgur.com/0OaZmrl.png)
**Sumber Kode:**
```
const xArray = [50,60,70,80,90,100,110,120,130,140,150];
const yArray = [7,8,8,9,9,9,10,11,14,14,15];

// Define Data
const data = [{
  x: xArray,
  y: yArray,
  mode: "lines",
  type: "scatter"
}];

// Define Layout
const layout = {
  xaxis: {range: [40, 160], title: {text: "Square Meters"}},
  yaxis: {range: [5, 16], title: {text: "Price in Millions"}},
  title: {text: "House Prices vs Size"}
};

// Display using Plotly
Plotly.newPlot("myPlot", data, layout);
```
### Grafik Gelembung (Bubble)
Grafik gelembung merupakan jenis grafik pencar yang penandanya memiliki variasi warna, ukuran, dan simbol. Data yang disajikan berupa 3 dimensi dengan dua sumbu, yaitu sumbu x dan y. Dimensi ketiga digambarkan oleh ukuran gelembung.
![Grafik Gelembung](https://i.imgur.com/Q8ZorLM.png)
**Sumber Kode:**
```
const xArray = [1,2,3,4];
const yArray = [10,20,30,40];

const trace1 = {
  x: xArray,
  y: yArray,
  mode: 'markers',
  marker: {
    color: ['red', 'green', 'blue', 'orange'],
    size: [20, 30, 40, 50]
  }
};

const data = [trace1];

const layout = {
  title: {text: "Plotting Bubbles"}
};

Plotly.newPlot('myPlot', data, layout);
```
### Grafik Linear
![Grafik Linear](https://i.imgur.com/hkar0ED.png)
**Sumber Kode:**
```
let exp = "x + 17";

// Generate values
const xValues = [];
const yValues = [];
for (let x = 0; x <= 10; x += 1) {
  yValues.push(eval(exp));
  xValues.push(x);
}

// Define Data
const data = [{
  x: xValues,
  y: yValues,
  mode: "lines"
}];

// Define Layout
const layout = {title: {text: "y = " + exp}};

// Display using Plotly
Plotly.newPlot("myPlot", data, layout);
```
### Grafik Beberapa Baris(Multiple lines)
![Grafik Beberapa Baris](https://i.imgur.com/2HqSeGF.png)
**Sumber Kode:**
```
let exp1 = "x";
let exp2 = "1.5*x";
let exp3 = "1.5*x + 7";

// Generate values
const x1Values = [];
const x2Values = [];
const x3Values = [];
const y1Values = [];
const y2Values = [];
const y3Values = [];

for (let x = 0; x <= 10; x += 1) {
  x1Values.push(x);
  x2Values.push(x);
  x3Values.push(x);
  y1Values.push(eval(exp1));
  y2Values.push(eval(exp2));
  y3Values.push(eval(exp3));
}

// Define Data
const data = [
  {x: x1Values, y: y1Values, mode:"lines"},
  {x: x2Values, y: y2Values, mode:"lines"},
  {x: x3Values, y: y3Values, mode:"lines"}
];

// Define Layout
const layout = {title: {text: "[y=" + exp1 + "] [y=" + exp2 + "] [y=" + exp3 + "]"}};

// Display using Plotly
Plotly.newPlot("myPlot", data, layout);
```

## Attribute
Beberapa atribut dalam `Plotly.js` untuk mengatur tampilan grafik:
| **Atribut** | **Fungsi** |
| -----------|------------ |
| `x` | Menentukan data di sumbu x. |
| `y` | Menentukan data di sumbu y. |
|`type` | Menentukan jenis grafik. |
| `orientation` | Menentukan arah grafik (horizontal atau vertikal). |
| `marker` | Mengatur warna dan ukuran penanda grafik. |
| `mode` | Menentukan bentuk tampilan data, misal garis, titik, atau keduanya. |
| `labels` | Menentukan label pada Grafik Pie. |
| `values` | Menentukan nilai pada Grafik Pie. |
| `hole` | Membuat dan menentukan ukuran lobang di Grafik Donat. |
| `layout` | Mengatur tampilan grafik, seperti judul dan sumbu. |

## Example
Berikut beberapa contoh `Plotly.js` dalam menampilkan data dengan bentuk Grafik:

###  code snipet 1 
Grafik Batang
![Contoh Grafik Batang](https://i.imgur.com/BDjEx43.png)
**Sumber Kode:**
```
const xArray = ["ShotCallers", "Training Days", "SWISH", "4SHOVILLE"];
const yArray = [270, 300, 350, 260];

const data = [{
  x:xArray,
  y:yArray,
  type:"bar",
  orientation:"v",
  marker: {color:"rgba(0,0,255,0.6)"}
}];

const layout = {title:{text:"Penjualan Album Lngshot 2026"}};

Plotly.newPlot("myPlot", data, layout);
```

###  code snipet 2
Grafik Donat
![Contoh Grafik Donat](https://i.imgur.com/mit6SQ6.png)
**Sumber Kode:**
```
const xArray = ["Transport", "Makan", "Dana Darurat", "Nabung", "Kuota"];
const yArray = [200000, 300000, 500000, 100000, 60000];

const layout = {title:{text:"Presentase Pengeluaran Uang Desember 2026"}};

const data = [{labels:xArray, values:yArray, hole:.4, type:"pie"}];

Plotly.newPlot("myPlot", data, layout);
```

###  code snipet 3
Grafik Gelembung
![Contoh Grafik Gelembung](https://i.imgur.com/d4BaINy.png)

**Sumber Kode:**
```
const xArray = ["Minggu", "Senin", "Selasa", "Rabu", "Kamis"];
const yArray = [8,9,6,12,16];

const trace1 = {
  x: xArray,
  y: yArray,
  mode: 'markers',
  marker: {
    color: ['red', 'green', 'blue', 'orange'],
    size: [20, 30, 10, 40, 50]
  }
};

const data = [trace1];

const layout = {
  title: {text: "Screentime 5 hari"}
};

Plotly.newPlot('myPlot', data, layout);
```

###  code snipet 4
Grafik Garis
![Contoh Grafik Garis](https://i.imgur.com/Kxvshti.png)
**Sumber Kode:**
```
const xArray = [5, 10, 15, 20, 25];
const yArray = [15, 35, 45, 65, 75];

// Define Data
const data = [{
  x: xArray,
  y: yArray,
  mode:"lines"
}];

// Define Layout
const layout = {
  xaxis: {range: [0, 30], title: {text: "Jumlah lagu"}},
  yaxis: {range: [0, 80], title: {text: "Durasi playlist(menit)"}},  
  title: {text: "Jumlah lagu vs. Durasi Playlist"}
};

// Display using Plotly
Plotly.newPlot("myPlot", data, layout);
```


###  code snipet 5
Grafik Batang Horizontal
![Contoh Grafik Batang Horizontal](https://i.imgur.com/DKaU78f.png)
**Sumber Kode:**
```
const xArray = [5, 10, 15, 20, 25];
const yArray = ["rock","hiphop","kpop","pop","R&B"];

const data = [{
  x: xArray,
  y: yArray,
  type: "bar",
  orientation: "h",
  marker: {color:"rgba(255,0,0,0.6)"}
}];

const layout = {title:{text:"Jumlah lagu berdasarkan genre musik"}};

Plotly.newPlot("myPlot", data, layout);
```

## Security and Privacy
Penting untuk memperhatikan data yang akan ditampilkan untuk menghindari peretasan data.

## Technical Summary
`Plotly,js` menggunakan fungsi `Plotly.newPlot()` untuk membuat dan mnentukan jenis dan tampilan grafik.

## Spesifications
- Nama teknologi: `Plotly.js`
- Jenis teknologi:Library JavaScript.
- Lisensi: Di bawah MIT.
- Fungsi: Visualisasi data dengan grafik.

## Compability
| **Teknologi** | **Kompatibilitas** |
|---------------|--------------------|
| HTML | Sebagai wadah untuk menampilkan grafik. |
| JavaScript | Membuat dan mengatur grafik. |
| Plotly.js | Library JavaScript untuk memvisualisasikan data. |
| Web Browser | Grafik ditampilkan melalui browser yang mendukung JavaScript. |

## Reference
-W3Schools. (n.d.). *Plotly.js*. https://www.w3schools.com/js/js_graphics_plotly.asp.


