| **date**	  | 2026-12-29 07:56:00 +0700                                                                              |
|-----------------|--------------------------------------------------------------------------------------------------------|
| **title**       | JS Chart.js                                                                                            |
| **group**       | JS Advanced                                                                                            |
| **sorts**	  | 259                                                                                                    |
| **terms**	  | programming                                                                                            |
| **owner**	  | Kayla Muthmainnah                                                                                      |
| **description** | A complete translation dan documentation of the Chart.js graphical visualization library in JavaScript |

## General
Chart.js adalah pustaka JavaScript gratis untuk membuat grafik berbasis HTML. Chart.js merupakan salah satu pustaka visualisasi paling sederhana untuk JavaScript dan dilengkapi berbagai jenis grafik bawaan:
- Scatter Plot
- Line Chart
- Bar Chart
- Pie Chart
- Donut Chart
- Bubble Chart
- Area Chart
- Radar Chart
- Mixed Chart

Cara Menggunakan Chart.js
1. Tambahkan tautan ke CDN (Content Delivery Network):
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.5.1"></script>
2. Tambahkan elemen <canvas> pada bagian HTML tempat grafik ingin digambar. Elemen canvas wajib memiliki id yang unik.

## Attribute

| Opsi / Jenis Grafik  | Tipe        | Deskripsi                                |
|----------------------|-------------|------------------------------------------|
| <canvas id="myChart">| Elemen HTML | Wadah tempat Chart.js menggambar grafik  |
| type: "bar"	       | String      | Membuat grafik batang (Bar Chart)        |
| type: "line"	       | String      | Membuat grafik garis (Line Chart)        |
| type: "pie"	       | String	     | Membuat grafik lingkaran (Pie Chart)     |
| type: "doughnut"     | String      | Membuat grafik donat (Doughnut Chart)    |
| type: "scatter"      | String	     | Membuat grafik sebar (Scatter Plot)      |
| indexAxis: 'y'       | Opsi	     | Mengubah grafik batang menjadi horizontal|

## Example

### code snipet 1

Menambahkan CDN dan elemen <canvas>:

<script src="[https://cdn.jsdelivr.net/npm/chart.js@4.5.1](https://cdn.jsdelivr.net/npm/chart.js@4.5.1)"></script>
<canvas id="myChart" style="width:100%;max-width:700px"></canvas>

### code snipet 2

Grafik Batang (Bar Chart):

const xValues = ["Italy", "France", "Spain", "USA", "Argentina"];
const yValues = [55, 49, 44, 24, 15];
const barColors = ["red", "green", "blue", "orange", "brown"];

new Chart("myChart", {
  type: "bar",
  data: {
    labels: xValues,
    datasets: [{
      backgroundColor: barColors,
      data: yValues
    }]
  },
  options: {}
});

### code snipet 3

Grafik Lingkaran (Pie Chart) dengan judul:

new Chart("myChart", {
  type: "pie",
  data: {
    labels: xValues,
    datasets: [{
      backgroundColor: barColors,
      data: yValues
    }]
  },
  options: {
    plugins: {
      title: {
        display: true,
        text: "World Wide Wine Production"
      }
    }
  }
});

### code snipet 4

Grafik Sebar (Scatter Plot):

const xyValues = [
  {x:50, y:7}, {x:60, y:8}, {x:70, y:8},
  {x:80, y:9}, {x:90, y:9}, {x:100, y:9},
  {x:110, y:10}, {x:120, y:11}, {x:130, y:14},
  {x:140, y:14}, {x:150, y:15}
];

new Chart("myChart", {
  type: "scatter",
  data: {
    datasets: [{
      pointRadius: 4,
      pointBackgroundColor: "rgba(0,0,255,1)",
      data: xyValues
    }]
  },
  options: {}
});

### code snipet 5

Grafik Garis Ganda (Multiple Lines):

const xValues = [100,200,300,400,500,600,700,800,900,1000];

new Chart("myChart", {
  type: "line",
  data: {
    labels: xValues,
    datasets: [{
      data: [860,1140,1060,1060,1070,1110,1330,2210,7830,2478],
      borderColor: "red",
      fill: false
    },{
      data: [1600,1700,1700,1900,2000,2700,4000,5000,6000,7000],
      borderColor: "green",
      fill: false
    },{
      data: [300,700,2000,5000,6000,4000,2000,1000,200,100],
      borderColor: "blue",
      fill: false
    }]
  },
  options: {
    plugins: { legend: { display: false } }
  }
});

## Security and Privacy
Saat memuat Chart.js melalui CDN pihak ketiga (cdn.jsdelivr.net), pastikan sumber CDN tepercaya. Untuk proyek produksi yang sensitif, pertimbangkan mengunduh dan menghosting file pustaka secara lokal.

## Technical Summary
- Canvas Rendering: Anda membuat grafik dengan new Chart(...), lalu Chart.js menggambarnya di elemen <canvas> HTML5.
- Kustomisasi: Atur warna batang di data.datasets, arah batang lewat options.indexAxis ('y' untuk horizontal), serta legenda dan judul di options.plugins.

## Spesifications
- Pustaka: Chart.js v4.5.1
- Elemen HTML: <canvas>
- Lisensi: MIT (open source)

## Compability

| Teknologi / Browser |	Status Kompatibilitas |	Keterangan               |
|---------------------|-----------------------|--------------------------|
| Semua browser modern|	Kompatibel penuh      |	Mendukung HTML5 <canvas> |

## Reference
W3Schools. (2026). Chart.js. W3Schools. https://www.w3schools.com/js/js_graphics_chartjs.asp