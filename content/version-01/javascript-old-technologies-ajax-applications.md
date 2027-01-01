---
date: 2026-12-27T09:00:00+07:00
title: "AJAX Applications"
group: "JavaScript"
sorts: 314
terms: "programming"
owner: Pasha Haikal Rabbaani
description: "An example of an HTML application that uses XML, HTTP, DOM, and JavaScript."
---

## General

Bagian ini menunjukkan beberapa aplikasi HTML yang menggunakan XML, HTTP, DOM, dan JavaScript.


### Dokumen XML yang Digunakan

Pada bahasan ini, seluruh contoh menggunakan file XML bernama `cd_catalog.xml` sebagai sumber data.


### Menampilkan Data XML ke dalam Tabel HTML

Contoh berikut melakukan perulangan pada setiap elemen `<CD>` di dalam file XML, lalu menampilkan nilai dari elemen `<ARTIST>` dan `<TITLE>` ke dalam tabel HTML:

```html
<table id="demo"></table>

<script>
function loadXMLDoc() {
  const xhttp = new XMLHttpRequest();
  xhttp.onload = function() {
    const xmlDoc = xhttp.responseXML;
    const cd = xmlDoc.getElementsByTagName("CD");
    myFunction(cd);
  };
  xhttp.open("GET", "cd_catalog.xml");
  xhttp.send();
}

function myFunction(cd) {
  let table = "<tr><th>Artist</th><th>Title</th></tr>";
  for (let i = 0; i < cd.length; i++) {
    table += "<tr><td>" +
      cd[i].getElementsByTagName("ARTIST")[0].childNodes[0].nodeValue +
      "</td><td>" +
      cd[i].getElementsByTagName("TITLE")[0].childNodes[0].nodeValue +
      "</td></tr>";
  }
  document.getElementById("demo").innerHTML = table;
}
</script>
```


### Menampilkan Data CD Pertama di dalam Elemen `<div>`

Contoh di bawah menggunakan sebuah fungsi untuk menampilkan elemen `<CD>` pertama ke dalam elemen HTML dengan `id="showCD"`:

**Contoh**
```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function() {
  const xmlDoc = xhttp.responseXML;
  const cd = xmlDoc.getElementsByTagName("CD");
  myFunction(cd, 0);
};
xhttp.open("GET", "cd_catalog.xml");
xhttp.send();

function myFunction(cd, i) {
  document.getElementById("showCD").innerHTML =
    "Artist: " +
    cd[i].getElementsByTagName("ARTIST")[0].childNodes[0].nodeValue +
    "<br>Title: " +
    cd[i].getElementsByTagName("TITLE")[0].childNodes[0].nodeValue +
    "<br>Year: " +
    cd[i].getElementsByTagName("YEAR")[0].childNodes[0].nodeValue;
}
```


### Navigasi Antar CD

Untuk berpindah antar data CD pada contoh di atas, buat fungsi `next()` dan `previous()`:

**Contoh**
```javascript
function next() {
  // display the next CD, unless you are on the last CD
  if (i < len - 1) {
    i++;
    displayCD(i);
  }
}

function previous() {
  // display the previous CD, unless you are on the first CD
  if (i > 0) {
    i--;
    displayCD(i);
  }
}
```


### Menampilkan Informasi Album Saat CD Diklik

Contoh terakhir menunjukkan cara menampilkan detail informasi album berdasarkan indeks `i` ketika pengguna mengklik salah satu item CD:

```javascript
function displayCD(i) {
  document.getElementById("showCD").innerHTML =
    "Artist: " +
    cd[i].getElementsByTagName("ARTIST")[0].childNodes[0].nodeValue +
    "<br>Title: " +
    cd[i].getElementsByTagName("TITLE")[0].childNodes[0].nodeValue +
    "<br>Year: " +
    cd[i].getElementsByTagName("YEAR")[0].childNodes[0].nodeValue;
}
```

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | JavaScript |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | AJAX Database |
| Materi lanjutan | AJAX Examples |
| Tags | -- |

## Example

### Code Snippet 1: Menampilkan Daftar Buku dari Data XML ke Tabel HTML
```javascript
const xmlString = `
<CATALOG>
  <BOOK>
    <TITLE>Pemrograman Web</TITLE>
    <AUTHOR>Budi</AUTHOR>
  </BOOK>
  <BOOK>
    <TITLE>Struktur Data</TITLE>
    <AUTHOR>Ani</AUTHOR>
  </BOOK>
</CATALOG>`;

const parser = new DOMParser();
const xmlDoc = parser.parseFromString(xmlString, "text/xml");
const books = xmlDoc.getElementsByTagName("BOOK");

let table = "<tr><th>Judul</th><th>Penulis</th></tr>";
for (let i = 0; i < books.length; i++) {
  const title = books[i].getElementsByTagName("TITLE")[0].childNodes[0].nodeValue;
  const author = books[i].getElementsByTagName("AUTHOR")[0].childNodes[0].nodeValue;
  table += `<tr><td>${title}</td><td>${author}</td></tr>`;
}

console.log(table);
```
**Output:**
```text
<tr><th>Judul</th><th>Penulis</th></tr><tr><td>Pemrograman Web</td><td>Budi</td></tr><tr><td>Struktur Data</td><td>Ani</td></tr>
```

### Code Snippet 2: Menampilkan Detail Item Pertama (Indeks `0`)
```javascript
const xmlString = `
<CATALOG>
  <CD>
    <ARTIST>Queen</ARTIST>
    <TITLE>Bohemian Rhapsody</TITLE>
    <YEAR>1975</YEAR>
  </CD>
</CATALOG>`;

const xmlDoc = new DOMParser().parseFromString(xmlString, "text/xml");
const cd = xmlDoc.getElementsByTagName("CD");

function tampilkanCD(cdList, i) {
  return "Artist: " + cdList[i].getElementsByTagName("ARTIST")[0].childNodes[0].nodeValue +
         " | Title: " + cdList[i].getElementsByTagName("TITLE")[0].childNodes[0].nodeValue +
         " | Year: " + cdList[i].getElementsByTagName("YEAR")[0].childNodes[0].nodeValue;
}

console.log(tampilkanCD(cd, 0));
```
**Output:**
```text
Artist: Queen | Title: Bohemian Rhapsody | Year: 1975
```

### Code Snippet 3: Simulasi Navigasi `next()` dan `previous()`
```javascript
const daftarAlbum = ["Album A (1999)", "Album B (2005)", "Album C (2012)"];
let i = 0;
const len = daftarAlbum.length;

function next() {
  if (i < len - 1) i++;
  console.log("Next ->", daftarAlbum[i]);
}

function previous() {
  if (i > 0) i--;
  console.log("Prev ->", daftarAlbum[i]);
}

next();
next();
previous();
```
**Output:**
```text
Next -> Album B (2005)
Next -> Album C (2012)
Prev -> Album B (2005)
```

### Code Snippet 4: Memilih dan Menampilkan Album Berdasarkan Indeks Klik
```javascript
const katalog = [
  { artist: "Dewa 19", title: "Separuh Nafas", year: 2000 },
  { artist: "Noah", title: "Separuh Aku", year: 2012 }
];

function displayCD(index) {
  const item = katalog[index];
  console.log(`Artist: ${item.artist}\nTitle: ${item.title}\nYear: ${item.year}`);
}

displayCD(1);
```
**Output:**
```text
Artist: Noah
Title: Separuh Aku
Year: 2012
```

### Code Snippet 5: Menghitung Total Elemen `<CD>` Sebelum Melakukan Iterasi
```javascript
const xmlData = `
<CATALOG>
  <CD><TITLE>Lagu 1</TITLE></CD>
  <CD><TITLE>Lagu 2</TITLE></CD>
  <CD><TITLE>Lagu 3</TITLE></CD>
</CATALOG>`;

const doc = new DOMParser().parseFromString(xmlData, "text/xml");
const semuaCD = doc.getElementsByTagName("CD");

console.log("Jumlah CD ditemukan:", semuaCD.length);
```
**Output:**
```text
Jumlah CD ditemukan: 3
```

## Security and Privacy

- **Keamanan:** nilai dari berkas XML dimasukkan ke halaman lewat `innerHTML`. Jika sumber datanya tidak tepercaya, hal ini dapat membuka celah *cross-site scripting* (XSS); gunakan `textContent` atau lakukan *escaping*.

## Technical Summary

--

## Specifications

--

## Compatibility

--

## Reference

- W3Schools. (n.d.). *XML applications*. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_ajax_applications.asp
