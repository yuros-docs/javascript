---
date: 2026-12-27T09:00:00+07:00
title: "JS D3.js"
group: "JavaScript"
sorts: "260"
terms: "programming"
owner: "Divania Choirunnisa"
description: "D3.js, a JavaScript library for working with data and creating visualizations on web pages."
---

## General
D3.js merupakan library JavaScript untuk mengolah data pada elemen HTML. Library ini mudah digunakan pada halaman web.

### Cara Menggunakan D3.js 
Untuk menggunakan D3.js di halaman web, tambahkan tautan library ke dalam dokumen HTML dengan tag `<script>`.

`<script src="https://cdn.jsdelivr.net/npm/d3@7.9.0/dist/d3.min.js"></script>`

Kode tersebut digunakan untuk memilih elemen `body`, lalu menambahkan paragraf berisi "Hello World!".

`d3.select("body").append("p").text("Hello World!");`

### Scatter Plot
![Scatter Plot](https://i.imgur.com/1caUmki.png)

**Sumber Kode:**
```
// Set Dimensions
const xSize = 500; 
const ySize = 500;
const margin = 40;
const xMax = xSize - margin*2;
const yMax = ySize - margin*2;

// Create Random Points
const numPoints = 100;
const data = [];
for (let i = 0; i < numPoints; i++) {
  data.push([Math.random() * xMax, Math.random() * yMax]);
}

// Append SVG Object to the Page
const svg = d3.select("#myPlot")
  .append("g")
  .attr("transform","translate(" + margin + "," + margin + ")");

// X Axis
const x = d3.scaleLinear()
  .domain([0, 500])
  .range([0, xMax]);

svg.append("g")
  .attr("transform", "translate(0," + yMax + ")")
  .call(d3.axisBottom(x));

// Y Axis
const y = d3.scaleLinear()
  .domain([0, 500])
  .range([ yMax, 0]);

svg.append("g")
  .call(d3.axisLeft(y));

// Dots
svg.append('g')
  .selectAll("dot")
  .data(data).enter()
  .append("circle")
  .attr("cx", function (d) { return d[0] } )
  .attr("cy", function (d) { return d[1] } )
  .attr("r", 3)
  .style("fill", "Red");
```

## Attribute
- `d3.select()`: Memilih elemen HTML yang ingin digunakan.
- `append()`: Menambahkan elemen baru ke dalam elemen yang dipilih.
- `attr()`: Mengatur atribut pada elemen SVG.
- `style()`: Mengatur tampilan.
- `text`: Menambahkan atau mengubah isi teks.
- `d3.scaleLinear()`: Membuat skala linear untuk memetakan nilai data ke posisi visual.
-`d3.axisBottom()`: Membuat sumbu horizontal pada bagian bawah grafik.
- `d3.axisLeft()`: Membuat sumbu vertikal di sebelah kiri.
- `selectAll()`: Memilih sekumpulan elemen berdasarkan nama atau jenis.
- `data()`: Menghubungkan kumpulan data dengan elemen visual. 

## Example
###  code snipet 1
```
const xSize = 400; 
const ySize = 400;
const margin = 30;
const xMax = xSize - margin*2;
const yMax = ySize - margin*2;

const numPoints = 50;
const data = [];
for (let i = 0; i < numPoints; i++) {
  data.push([Math.random() * xMax, Math.random() * yMax]);
}

const svg = d3.select("#myPlot")
  .append("g")
  .attr("transform","translate(" + margin + "," + margin + ")");

const x = d3.scaleLinear()
  .domain([0, 400])
  .range([0, xMax]);

svg.append("g")
  .attr("transform", "translate(0," + yMax + ")")
  .call(d3.axisBottom(x));

const y = d3.scaleLinear()
  .domain([0, 400])
  .range([ yMax, 0]);

svg.append("g")
  .call(d3.axisLeft(y));

svg.append('g')
  .selectAll("dot")
  .data(data).enter()
  .append("circle")
  .attr("cx", function (d) { return d[0] } )
  .attr("cy", function (d) { return d[1] } )
  .attr("r", 4)
  .style("fill", "Blue");
```

###  code snipet 2
```
const xSize = 600; 
const ySize = 600;
const margin = 50;
const xMax = xSize - margin*2;
const yMax = ySize - margin*2;

const numPoints = 80;
const data = [];
for (let i = 0; i < numPoints; i++) {
  data.push([Math.random() * xMax, Math.random() * yMax]);
}

const svg = d3.select("#myPlot")
  .append("g")
  .attr("transform","translate(" + margin + "," + margin + ")");

const x = d3.scaleLinear()
  .domain([0, 600])
  .range([0, xMax]);

svg.append("g")
  .attr("transform", "translate(0," + yMax + ")")
  .call(d3.axisBottom(x));

const y = d3.scaleLinear()
  .domain([0, 600])
  .range([ yMax, 0]);

svg.append("g")
  .call(d3.axisLeft(y));

svg.append('g')
  .selectAll("dot")
  .data(data).enter()
  .append("circle")
  .attr("cx", function (d) { return d[0] } )
  .attr("cy", function (d) { return d[1] } )
  .attr("r", 5)
  .style("fill", "Green");
```

###  code snipet 3
```
const xSize = 500; 
const ySize = 300;
const margin = 20;
const xMax = xSize - margin*2;
const yMax = ySize - margin*2;

const numPoints = 60;
const data = [];
for (let i = 0; i < numPoints; i++) {
  data.push([Math.random() * xMax, Math.random() * yMax]);
}

const svg = d3.select("#myPlot")
  .append("g")
  .attr("transform","translate(" + margin + "," + margin + ")");

const x = d3.scaleLinear()
  .domain([0, 500])
  .range([0, xMax]);

svg.append("g")
  .attr("transform", "translate(0," + yMax + ")")
  .call(d3.axisBottom(x));

const y = d3.scaleLinear()
  .domain([0, 300])
  .range([ yMax, 0]);

svg.append("g")
  .call(d3.axisLeft(y));

svg.append('g')
  .selectAll("dot")
  .data(data).enter()
  .append("circle")
  .attr("cx", function (d) { return d[0] } )
  .attr("cy", function (d) { return d[1] } )
  .attr("r", 3)
  .style("fill", "Orange");
```

###  code snipet 4
```
const xSize = 450; 
const ySize = 450;
const margin = 35;
const xMax = xSize - margin*2;
const yMax = ySize - margin*2;

const numPoints = 120;
const data = [];
for (let i = 0; i < numPoints; i++) {
  data.push([Math.random() * xMax, Math.random() * yMax]);
}

const svg = d3.select("#myPlot")
  .append("g")
  .attr("transform","translate(" + margin + "," + margin + ")");

const x = d3.scaleLinear()
  .domain([0, 450])
  .range([0, xMax]);

svg.append("g")
  .attr("transform", "translate(0," + yMax + ")")
  .call(d3.axisBottom(x));

const y = d3.scaleLinear()
  .domain([0, 450])
  .range([ yMax, 0]);

svg.append("g")
  .call(d3.axisLeft(y));

svg.append('g')
  .selectAll("dot")
  .data(data).enter()
  .append("circle")
  .attr("cx", function (d) { return d[0] } )
  .attr("cy", function (d) { return d[1] } )
  .attr("r", 2)
  .style("fill", "Purple");
  ```

###  code snipet 5
```
const xSize = 700; 
const ySize = 500;
const margin = 60;
const xMax = xSize - margin*2;
const yMax = ySize - margin*2;

const numPoints = 150;
const data = [];
for (let i = 0; i < numPoints; i++) {
  data.push([Math.random() * xMax, Math.random() * yMax]);
}

const svg = d3.select("#myPlot")
  .append("g")
  .attr("transform","translate(" + margin + "," + margin + ")");

const x = d3.scaleLinear()
  .domain([0, 700])
  .range([0, xMax]);

svg.append("g")
  .attr("transform", "translate(0," + yMax + ")")
  .call(d3.axisBottom(x));

const y = d3.scaleLinear()
  .domain([0, 500])
  .range([ yMax, 0]);

svg.append("g")
  .call(d3.axisLeft(y));

svg.append('g')
  .selectAll("dot")
  .data(data).enter()
  .append("circle")
  .attr("cx", function (d) { return d[0] } )
  .attr("cy", function (d) { return d[1] } )
  .attr("r", 6)
  .style("fill", "Black");
  ```

## Security and Privacy
Sumber tidak mejelaskan secara khusus aspek keamanan dan privasi.

## Technical Summary
D3.js library JavaScript yang memanipulasi elemen dokumen untuk mendukung pembuatan visualisasi data. D3.js memanfaatkan SVG untuk menampilkan titik dan membangun sumbu koordinat berdasarkan data yang tersedia.

## Spesifications
- Nama library: D3.js
- Bahasa Pemrograman: JavaScript
- Jenis Visualisasi: Scatter Plot
- Elemen Visual: SVG
- Sumber Data: Datanya acak menggunakan `Math.random()`

## Compability
| **Komponen** | **Kompatibilitas** |
|-------| ------- |
| JavaScript | Untuk menjalankan fungsi D3.js. |
| HTML | Dapat digunakan pada halaman HTML. |
| SVG | Mendukung pembuatan elemen visual seperti titik, garis, dan sumbu. |
| Web Browser | Dapat dijalankan melalui browser yang mendukung JavaScript dan SVG. |
| CDN | Dapat dimuat melalui tautan CDN tanpa harus instalasi. |

## Reference
- D3.js.(n.d.). *D3 Selection*. https://d3js.org/d3-selection
- D3.js. (n.d.). *D3 Scales: Linear Scales*. https://d3js.org/d3-scale/linear
- D3.js. (n.d.). *D3 Axis*. https://d3js.org/d3-axis
- W3Schools. (n.d.).  *JS Graphics: JS D3.js*. https://www.w3schools.com/js/js_graphics_d3js.asp


