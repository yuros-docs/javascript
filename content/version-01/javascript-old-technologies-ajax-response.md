---
date: 2026-12-27T09:00:00+07:00
title: "AJAX Response"
group: "JavaScript"
sorts: 320
terms: "programming"
owner: Pasha Haikal Rabbaani
description: "XMLHttpRequest properties and methods for reading server responses."
---

## General

### Properti Respons Server
| Properti | Deskripsi |
| :--- | :--- |
| `responseText` | Mendapatkan data respons dalam bentuk *string* |
| `responseXML` | Mendapatkan data respons dalam bentuk data XML |

#### Properti `responseText`
Properti `responseText` mengembalikan respons dari server sebagai *string* JavaScript, sehingga dapat digunakan sebagaimana mestinya:

**Contoh**
```javascript
document.getElementById("demo").innerHTML = xhttp.responseText;
```

#### Properti `responseXML`
Objek `XMLHttpRequest` memiliki *parser* XML bawaan.

Properti `responseXML` mengembalikan respons dari server sebagai objek XML DOM.

Dengan menggunakan properti ini, kamu dapat mengurai (*parse*) respons tersebut sebagai objek XML DOM:

**Contoh**
Meminta berkas `cd_catalog.xml` dan mengurai responsnya:

```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function() {
  const xmlDoc = xhttp.responseXML;
  const x = xmlDoc.getElementsByTagName("ARTIST");

  let txt = "";
  for (let i = 0; i < x.length; i++) {
    txt += x[i].childNodes[0].nodeValue + "<br>";
  }
  document.getElementById("demo").innerHTML = txt;
};
xhttp.open("GET", "cd_catalog.xml");
xhttp.send();
```


### Metode Respons Server

| Metode | Deskripsi |
| :--- | :--- |
| `getResponseHeader()` | Mengembalikan informasi *header* tertentu dari sumber daya server |
| `getAllResponseHeaders()` | Mengembalikan semua informasi *header* dari sumber daya server |

#### Metode `getAllResponseHeaders()`
Metode `getAllResponseHeaders()` mengembalikan seluruh informasi *header* dari respons server.

**Contoh**
```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function() {
    document.getElementById("demo").innerHTML =
    this.getAllResponseHeaders();
}
xhttp.open("GET", "ajax_info.txt");
xhttp.send();
```

#### Metode `getResponseHeader()`
Metode `getResponseHeader()` mengembalikan informasi *header* spesifik dari respons server.

**Contoh**
```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function() {
    document.getElementById("demo").innerHTML =
    this.getResponseHeader("Last-Modified");
}
xhttp.open("GET", "ajax_info.txt");
xhttp.send();
```

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | JavaScript |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | AJAX Request |
| Materi lanjutan | AJAX XML File |
| Tags | -- |

## Example

### Code Snippet 1: Mengambil Teks Biasa dengan `responseText`
```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function() {
  console.log("Isi file:", this.responseText);
};
xhttp.open("GET", "info_kampus.txt", true);
xhttp.send();
```
**Output:**
```text
Isi file: Kampus buka Senin-Jumat pukul 08.00 - 16.00 WIB.
```

### Code Snippet 2: Mengurai Data XML dengan `responseXML`
```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function() {
  const xmlDoc = this.responseXML;
  const judul = xmlDoc.getElementsByTagName("TITLE")[0].childNodes[0].nodeValue;
  console.log("Judul pertama:", judul);
};
xhttp.open("GET", "katalog_buku.xml", true);
xhttp.send();
```
**Output:**
```text
Judul pertama: Algoritma dan Struktur Data
```

### Code Snippet 3: Membaca Satu Header Spesifik dengan `getResponseHeader()`
```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function() {
  const tipe = this.getResponseHeader("Content-Type");
  console.log("Tipe konten:", tipe);
};
xhttp.open("GET", "data.json", true);
xhttp.send();
```
**Output:**
```text
Tipe konten: application/json; charset=utf-8
```

### Code Snippet 4: Membaca Semua Header dengan `getAllResponseHeaders()`
```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function() {
  console.log(this.getAllResponseHeaders());
};
xhttp.open("GET", "ajax_info.txt", true);
xhttp.send();
```
**Output:**
```text
content-length: 54
content-type: text/plain; charset=utf-8
last-modified: Thu, 24 Dec 2026 11:00:00 GMT
```

### Code Snippet 5: Parsing JSON dari `responseText`
```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function() {
  const data = JSON.parse(this.responseText);
  console.log("Nama Anggota:", data.nama, "| Status:", data.aktif);
};
xhttp.open("GET", "anggota.json", true);
xhttp.send();
```
**Output:**
```text
Nama Anggota: Loid | Status: true
```

## Security and Privacy

- **Keamanan:** data dari server yang tidak tepercaya jangan dimasukkan lewat `innerHTML`, karena dapat membuka celah *cross-site scripting* (XSS). Gunakan `textContent` untuk menampilkan teks.
- **Privasi:** jangan menampilkan atau mencatat isi respons dan *header* yang memuat data sensitif.

## Technical Summary

--

## Specifications

--

## Compatibility

--

## Reference

- W3Schools. (n.d.). *AJAX - server response*. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_ajax_http_response.asp
