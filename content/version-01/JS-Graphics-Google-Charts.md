---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Google Chart"
group: "JavaScript"
sorts: 261
terms: "programing"
owner: "Nur Adelia Sispa"
description: "Explanation of Google Chart in JavaScript along with its code examples."
---

## General

Google Chart adalah library dari Google untuk menampilkan data dalam bentuk grafik di halaman web, seperti grafik lingkaran, batang, kolom, dan garis.

Langkahnya: siapkan `<div>` sebagai tempat grafik, muat library, siapkan data, atur opsi, lalu gambar grafiknya dengan `draw()`.

## Attribute

| Istilah | Penjelasan |
|---|---|
| `loader.js` | File pemuat Google Chart |
| `google.charts.load()` | Memuat paket grafik |
| `setOnLoadCallback()` | Menjalankan fungsi setelah library siap |
| `arrayToDataTable()` | Mengubah array menjadi tabel data |
| `options` | Pengaturan grafik, misalnya judul |
| `draw()` | Menggambar grafik |

## Example

Bentuk umum:

```html
<div id="grafik" style="width:500px; height:300px"></div>
<script src="https://www.gstatic.com/charts/loader.js"></script>
<script>
google.charts.load("current", { packages: ["corechart"] });
google.charts.setOnLoadCallback(gambar);

function gambar() {
  const data = google.visualization.arrayToDataTable([
    ["Label", "Jumlah"],
    ["A", 10]
  ]);
  const chart = new google.visualization.PieChart(document.getElementById("grafik"));
  chart.draw(data, { title: "Judul" });
}
</script>
```

Untuk setiap contoh di bawah, pakai bentuk umum di atas lalu ganti isi fungsi `gambar()`.

### code snipet 1

Pembagian uang jajan (grafik lingkaran).

```javascript
function gambar() {
  const data = google.visualization.arrayToDataTable([
    ["Kebutuhan", "Rupiah"],
    ["Makan", 50000],
    ["Transportasi", 30000],
    ["Tabungan", 20000]
  ]);
  const chart = new google.visualization.PieChart(document.getElementById("grafik"));
  chart.draw(data, { title: "Uang Jajan" });
}
```

Output:

```
Grafik lingkaran: Makan 50%, Transportasi 30%, Tabungan 20%
```

### code snipet 2

Jam belajar (grafik kolom).

```javascript
function gambar() {
  const data = google.visualization.arrayToDataTable([
    ["Hari", "Jam"],
    ["Senin", 2],
    ["Selasa", 3],
    ["Rabu", 1]
  ]);
  const chart = new google.visualization.ColumnChart(document.getElementById("grafik"));
  chart.draw(data, { title: "Jam Belajar" });
}
```

Output:

```
Grafik kolom: Senin 2, Selasa 3, Rabu 1
```

### code snipet 3

Buku yang dipinjam (grafik batang mendatar).

```javascript
function gambar() {
  const data = google.visualization.arrayToDataTable([
    ["Jenis", "Jumlah"],
    ["Novel", 14],
    ["Komik", 9],
    ["Pelajaran", 21]
  ]);
  const chart = new google.visualization.BarChart(document.getElementById("grafik"));
  chart.draw(data, { title: "Buku Dipinjam" });
}
```

Output:

```
Grafik batang: Novel 14, Komik 9, Pelajaran 21
```

### code snipet 4

Perkembangan tabungan (grafik garis).

```javascript
function gambar() {
  const data = google.visualization.arrayToDataTable([
    ["Bulan", "Saldo"],
    ["Januari", 100000],
    ["Februari", 175000],
    ["Maret", 230000]
  ]);
  const chart = new google.visualization.LineChart(document.getElementById("grafik"));
  chart.draw(data, { title: "Tabungan" });
}
```

Output:

```
Grafik garis naik: 100000, 175000, 230000
```

### code snipet 5

Kegiatan sehari (grafik donat).

```javascript
function gambar() {
  const data = google.visualization.arrayToDataTable([
    ["Kegiatan", "Jam"],
    ["Tidur", 8],
    ["Kuliah", 6],
    ["Belajar", 3],
    ["Lainnya", 7]
  ]);
  const chart = new google.visualization.PieChart(document.getElementById("grafik"));
  chart.draw(data, { title: "Kegiatan Harian", pieHole: 0.4 });
}
```

Output:

```
Grafik donat: Tidur 33.3%, Kuliah 25%, Belajar 12.5%, Lainnya 29.2%
```

## Security and Privacy

- Library dimuat dari server Google, jadi browser pengguna terhubung ke pihak ketiga.
- Jangan menampilkan data pribadi di grafik yang bisa diakses umum.

## Technical Summary

- Grafik digambar setelah library selesai dimuat.
- Paket `corechart` mencakup grafik lingkaran, batang, kolom, dan garis.

## Spesifications

| Item | Keterangan |
|---|---|
| Library | Google Charts |
| Bahasa | JavaScript |
| Tampilan | SVG/HTML di browser |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Tanpa plugin |
| Browser HP | Ya | Ukuran grafik perlu disesuaikan |
| Offline | Tidak | Library dimuat dari internet |

## Reference

- W3Schools. (n.d.). *JavaScript Google Chart*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_graphics_google_chart.asp
