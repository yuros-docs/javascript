---
date: 2026-12-29T19:11:00+07:00
title: "JSONP"
group: "JavaScript"
sorts:  327
terms: "Programing"
owner: "Annisa Salsabila"
description: "The concept of JSONP, how JSONP works to retrieve data from a different domain, the use of the <script> tag, callback functions, and the dynamic implementation of JSONP to receive data from a server."
---

## General 
JSONP adalah singkatan dari JSON with Padding. JSONP merupakan teknik lama yang digunakan untuk mengambil data JSON dari domain lain tanpa menggunakan objek XMLHttpRequest. Teknik ini memanfaatkan tag `<script>` untuk meminta dan menjalankan data dari server. Saat ini, aplikasi modern lebih banyak menggunakan `fetch()` dengan CORS sebagai pengganti JSONP. 

## Attribute
| Komponen | Fungsi |
|---|---|
| JSONP | Teknik untuk mengambil data JSON dari domain lain menggunakan tag script. |
| `<script>` | Digunakan untuk meminta dan menjalankan data JavaScript dari server. |
| `src` | Menentukan alamat sumber skrip yang akan dimuat. |
| Callback Function | Fungsi JavaScript yang digunakan untuk menerima dan mengolah data dari server. |
| `document.createElement()` | Membuat elemen HTML baru secara dinamis. |
| `document.body.appendChild()` | Menambahkan elemen script ke dalam dokumen HTML. |
| `JSON.stringify()` | Mengubah objek JavaScript menjadi string JSON. |
| `json_decode()` | Mengubah string JSON menjadi objek atau array dalam PHP. |
| `json_encode()` | Mengubah objek atau array PHP menjadi format JSON. |
| `innerHTML` | Menampilkan data ke dalam elemen HTML. |
| `$_GET` | Mengambil nilai parameter yang dikirim melalui URL menggunakan metode GET. |

## Security and Privacy
JSONP memiliki risiko keamanan karena data yang diterima akan dijalankan sebagai kode JavaScript. Oleh karena itu teknik JSONP hanya boleh digunakan dari server terpercaya.

## Technical Summary

### Cara Kerja JSONP
JSONP bekerja dengan cara membungkus data JSON ke dalam pemanggilan fungsi JavaScript. JSONP memanfaatkan tag `<script>` untuk mengambil data dari domain lain. Hal ini karena browser mengizinkan pemanggilan file JavaScript dari domain berbeda.
Contoh:  
```HTML
<script src="demo_jsonp.php"></script>
```  
Berbeda dengan `XMLHttpRequest`, JSONP menggunakan file skrip untuk mengambil data dari server.

### File Server
Server mengirimkan data JSON yang dibungkus dalam pemanggila fungsi JavaScript.
Contoh:
```php  
<?php
$myJSON = '{ "name":"John", "age":30, "city":"New York" }';

echo "myFunc(".$myJOSN.");";
?>  
```
Kode tersebut mengirimkan data JSON sebagai parameter ke fungsi myFunc(). 

### Fungsi JavaScript
Di sisi browser, fungsi myFunc() digunakan untuk menerima dan menampilkan data yang dikirimkan server.  
Contoh:  
```javascript
function myFunc(myObj) {
  document.getElementById("demo").innerHTML = myObj.name;
}
```
Fungsi tersebut mengambil nilai `name` dari data JSON dan menampilkannya pada elemen HTML dengan ID `demo`.

### Membuat Tag Script Dinamis
Tag `<script>` juga dapat dibuat menggunakan JavaScript ketika dibutuhkan, misalnya setelah tombol diklik.  
Contoh:  
```javascript
function clickButton() {
  let s = document.createElement("script");
  s.src = "demo_jsonp.php";
  document.body.appendChild(s);
}
```

### Hasil JSONP DInamis
Contoh-contoh di atas masih sangat statis.
Buat contoh tersebut dinamis dengan mengirimkan JSON ke file PHP, dan biarkan file PHP mengembalikan objek JSON berdasarkan informasi yang diterimanya.
```php
<?php
header("Content-Type: application/json; charset=UTF-8");
$obj = json_decode($_GET["x"], false);

$conn = new mysqli("myServer", "myUser", "myPassword", "Northwind");
$result = $conn->query("SELECT name FROM ".$obj->$table." LIMIT ".$obj->$limit);
$outp = array();
$outp = $result->fetch_all(MYSQLI_ASSOC);

echo "myFunc(".json_encode($outp).")";
?>
```
Penjelasan FIle PHP
* Konversikan permintaan menjadi sebuah objek, menggunakan fungsi PHP json_decode() .
* Akses basis data, dan isi array dengan data yang diminta.
* Tambahkan array ke dalam sebuah objek.
* Konversikan array ke dalam format JSON menggunakan fungsi json_encode() .
* Bungkus objek yang dikembalikan dengan "myFunc()".

Contoh JavaScript
Fungsi "myFunc" akan dipanggil dari file php:
```javascript
const obj = { table: "products", limit: 10 };
let s = document.createElement("script");
s.src = "jsonp_demo_db.php?x=" + JSON.stringify(obj);
document.body.appendChild(s);

function myFunc(myObj) {
  let txt = "";
  for (let x in myObj) {
    txt += myObj[x].name + "<br>";
  }
  document.getElementById("demo").innerHTML = txt;
}
```

### Fungsi Callback
Callback digunakan untuk menentukan fungsi JavaScript yang akan dipanggil oleh server setelah data berhasil dikirimkan.  
Contoh:  
```javascript
let s = document.createElement("script");
s.src = "jsonp_demo_db.php?callback=myDisplayFunction";
document.body.appendChild(s);
```

## Example
### Contoh 1
```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>
<script src="data.php"></script>

</body>
</html>
```

### Contoh 2
```php
<?php
$data = '{ "judul":"Laskar Pelangi", "penulis":"Andrea Hirata" }';

echo "myFunc(" . $data . ");";
?>
```

### Contoh 3
```html
<!DOCTYPE html>
<html>
<body>

<h2>Data Buku</h2>
<p id="demo"></p>

<script>
function myFunc(data) {
    document.getElementById("demo").innerHTML = data.judul;
}
</script>

<script src="data.php"></script>

</body>
</html>
```

### Contoh 4
```
<button onclick="panggilData()">Tampilkan Data</button>

<p id="demo"></p>

<script>
function myFunc(data) {
    document.getElementById("demo").innerHTML = data.judul;
}

function panggilData() {
    let script = document.createElement("script");
    script.src = "data.php";
    document.body.appendChild(script);
}
</script>

</body>
</html>
```
### Contoh 5
```php
<?php
$data = [
    ["judul" => "Laskar Pelangi"],
    ["judul" => "Bumi Manusia"],
    ["judul" => "Negeri 5 Menara"]
];

echo "myFunc(" . json_encode($data) . ");";
?>
```

## Security and Privacy
JSONP memiliki risiko keamanan karena data yang diterima akan dijalankan sebagai kode JavaScript. Oleh karena itu teknik JSONP hanya boleh digunakan dari server terpercaya.

## Technical Summary

### Cara Kerja JSONP
JSONP bekerja dengan cara membungkus data JSON ke dalam pemanggilan fungsi JavaScript. JSONP memanfaatkan tag `<script>` untuk mengambil data dari domain lain. Hal ini karena browser mengizinkan pemanggilan file JavaScript dari domain berbeda.
Contoh:  
```HTML
<script src="demo_jsonp.php"></script>
```  
Berbeda dengan `XMLHttpRequest`, JSONP menggunakan file skrip untuk mengambil data dari server.

### File Server
Server mengirimkan data JSON yang dibungkus dalam pemanggila fungsi JavaScript.
Contoh:
```php  
<?php
$myJSON = '{ "name":"John", "age":30, "city":"New York" }';

echo "myFunc(".$myJOSN.");";
?>  
```
Kode tersebut mengirimkan data JSON sebagai parameter ke fungsi myFunc(). 

### Fungsi JavaScript
Di sisi browser, fungsi myFunc() digunakan untuk menerima dan menampilkan data yang dikirimkan server.  
Contoh:  
```javascript
function myFunc(myObj) {
  document.getElementById("demo").innerHTML = myObj.name;
}
```
Fungsi tersebut mengambil nilai `name` dari data JSON dan menampilkannya pada elemen HTML dengan ID `demo`.

### Membuat Tag Script Dinamis
Tag `<script>` juga dapat dibuat menggunakan JavaScript ketika dibutuhkan, misalnya setelah tombol diklik.  
Contoh:  
```javascript
function clickButton() {
  let s = document.createElement("script");
  s.src = "demo_jsonp.php";
  document.body.appendChild(s);
}
```

### Hasil JSONP DInamis
Contoh-contoh di atas masih sangat statis.
Buat contoh tersebut dinamis dengan mengirimkan JSON ke file PHP, dan biarkan file PHP mengembalikan objek JSON berdasarkan informasi yang diterimanya.
```php
<?php
header("Content-Type: application/json; charset=UTF-8");
$obj = json_decode($_GET["x"], false);

$conn = new mysqli("myServer", "myUser", "myPassword", "Northwind");
$result = $conn->query("SELECT name FROM ".$obj->$table." LIMIT ".$obj->$limit);
$outp = array();
$outp = $result->fetch_all(MYSQLI_ASSOC);

echo "myFunc(".json_encode($outp).")";
?>
```
Penjelasan FIle PHP
* Konversikan permintaan menjadi sebuah objek, menggunakan fungsi PHP json_decode() .
* Akses basis data, dan isi array dengan data yang diminta.
* Tambahkan array ke dalam sebuah objek.
* Konversikan array ke dalam format JSON menggunakan fungsi json_encode() .
* Bungkus objek yang dikembalikan dengan "myFunc()".

Contoh JavaScript
Fungsi "myFunc" akan dipanggil dari file php:
```javascript
const obj = { table: "products", limit: 10 };
let s = document.createElement("script");
s.src = "jsonp_demo_db.php?x=" + JSON.stringify(obj);
document.body.appendChild(s);

function myFunc(myObj) {
  let txt = "";
  for (let x in myObj) {
    txt += myObj[x].name + "<br>";
  }
  document.getElementById("demo").innerHTML = txt;
}
```

### Fungsi Callback
Callback digunakan untuk menentukan fungsi JavaScript yang akan dipanggil oleh server setelah data berhasil dikirimkan.  
Contoh:  
```javascript
let s = document.createElement("script");
s.src = "jsonp_demo_db.php?callback=myDisplayFunction";
document.body.appendChild(s);
```

## Specifications
| Komponen | Spesifikasi |
|---|---|
| Teknik | JSONP (JSON with Padding) |
| Bahasa pemrograman | JavaScript dan PHP |
| Format data | JSON |
| Metode pengambilan data | Tag `<script>` |
| Fungsi pengolahan data | Callback Function |
| Protokol komunikasi | HTTP atau HTTPS |
| Metode pengiriman parameter | URL dengan metode GET |
| Pengolahan data server | PHP |
| Basis data | MySQL (untuk contoh JSONP dinamis) |
| Pengodean karakter | UTF-8 |
| Editor | Visual Studio Code atau editor teks lainnya |

## Compatibility
| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| HTML5 | Mendukung | Digunakan untuk membuat struktur halaman dan menampilkan data. |
| CSS3 | Mendukung | Dapat digunakan untuk mengatur tampilan halaman yang menggunakan JSONP. |
| JavaScript | Mendukung | Digunakan untuk membuat tag script, menjalankan callback, dan mengolah data. |
| PHP | Mendukung | Digunakan pada server untuk menghasilkan data JSONP. |
| MySQL | Mendukung | Dapat digunakan untuk mengambil data dari basis data pada implementasi JSONP dinamis. |
| Web Browser | Mendukung | Browser yang mendukung JavaScript dan pemuatan skrip eksternal dapat menjalankan JSONP. |
| XMLHttpRequest | Tidak digunakan secara langsung | JSONP menggunakan tag script sebagai alternatif teknik pengambilan data lintas domain. |
| Fetch API | Alternatif modern | Dapat digunakan untuk mengambil data lintas domain dengan dukungan konfigurasi CORS dari server. |

## Reference
W3Schools. (n.d.). JavaScript JSONP. https://www.w3schools.com/js/js_json_jsonp.asp
