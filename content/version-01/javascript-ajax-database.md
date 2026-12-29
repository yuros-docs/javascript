---
date: 2026-12-27T17:26:00+07:00
title: JavaScript AJAX Database
group: JS AJAX
sorts: 4
terms: Programming, javascript, ajax, database, XMLHttpRequest, PHP
owner: Shofi Naqiyya Zahida
description: About using AJAX to take information from database without refresh the web page.
---
## General
AJAX dapat digunakan untuk menghubungkan halaman web dengan database. Dengan AJAX, halaman web bisa mengambil informasi dari server tanpa harus dimuat ulang.

Contohnya, ketika pengguna memilih nama pelanggan dari daftar, informasi pelanggan akan ditampilkan secara otomatis.
## Attributes
### 1. AJAX Database Example
AJAX digunakan untuk mengambil data pelanggan dari database dan menampilkannya pada halaman web.
### 2. Fungsi showCustomer()
`showCustomer()` adalah fungsi yang dijalankan ketika pengguna memilih pelanggan dari daftar. Fungsi ini dipanggil menggunakan event `onchange.`
### 3. Memeriksa Pilihan Pengguna
Program memeriksa apakah pengguna sudah memilih pelanggan. Jika belum, bagian hasil akan dikosongkan dan fungsi dihentikan menggunakan return.
```
if (str == "") {
    document.getElementById("txtHint").innerHTML = "";
    return;
}
```
### 4. Membuat XMLHttpRequest
`XMLHttpRequest` digunakan untuk membuat permintaan data ke server.
```
const xhttp = new XMLHttpRequest();
```
### 5. Menerima Respons Server
`onload` digunakan untuk menjalankan kode ketika respons dari server sudah diterima. Hasilnya ditampilkan menggunakan `innerHTML.`
```
xhttp.onload = function() {
    document.getElementById("txtHint").innerHTML = this.responseText;
}
```
### 6. Mengirim Permintaan ke Server
`open()` digunakan untuk menentukan jenis permintaan dan alamat file server. Sementara itu, `send()` digunakan untuk mengirim permintaan tersebut.
```
xhttp.open("GET", "getcustomer.php?q="+str);
xhttp.send();
```
### 7. AJAX Server Page
Permintaan dari JavaScript diproses oleh file PHP bernama `getcustomer.php`. File tersebut menjalankan query ke database, mengambil data pelanggan, lalu mengirimkan hasilnya kembali dalam bentuk tabel HTML.
## Example
### Code snippet 1 - Memeriksa Pilihan Pelanggan
```
if (str == "") {
    document.getElementById("txtHint").innerHTML = "";
    return;
}
```
### Code snippet 2 - Membuat XMLHttpRequest
```
const xhttp = new XMLHttpRequest();
```
### Code snippet 3 - Menerima Respons Server
```
xhttp.onload = function() {
    document.getElementById("txtHint").innerHTML = this.responseText;
}
```
### Code snippet 4 - Membuka Permintaan GET
```
xhttp.open("GET", "getcustomer.php?q="+str);
```
### Code snippet 5 - Mengirim Permintaan
```
xhttp.send();
```
## Security and Privacy
Penggunaan AJAX yang terhubung dengan database perlu memperhatikan keamanan data.
## Technical Summary
AJAX Database digunakan untuk mengambil informasi dari database melalui server tanpa memuat ulang halaman web. Prosesnya menggunakan XMLHttpRequest untuk mengirim permintaan, onload untuk menerima respons, serta innerHTML untuk menampilkan hasilnya. Pada contoh W3Schools, server menggunakan PHP untuk mengambil data pelanggan dari database.
## Spesifications
- JavaScript untuk menjalankan fungsi AJAX.
- XMLHttpRequest untuk mengirim dan menerima permintaan HTTP.
- PHP untuk memproses permintaan pada server.
- Database untuk menyimpan dan menyediakan data pelanggan.
- HTML untuk menampilkan hasil data pada halaman web.
## Compability
| Teknologi | Kegunaan |
|---|---|
| HTML | Menampilkan elemen halaman web. |
| JavaScript | Menjalankan fungsi AJAX. |
| XMLHttpRequest | Mengirim dan menerima permintaan HTTP. |
| PHP | Memproses permintaan pada server. |
| Database | Menyimpan dan menyediakan data pelanggan. |
## Reference
W3Schools. (n.d.). _JavaScript AJAX database_. [W3schools.](https://www.w3schools.com/js/js_ajax_database.asp)
