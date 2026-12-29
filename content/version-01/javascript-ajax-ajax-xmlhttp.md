---
date: 2026-12-29T06:29:00+0700
title: "JS AJAX XMLHttp"
group: "JavaScript"
sorts: 322
terms: "programming"
owner: Ayu Kamila
description: "Understand the use of the XMLHttpRequest object in JavaScript to exchange data with the server without reloading the entire web page."
---

## General
XMLHttpRequest merupakan objek JavaScript yang menjadi salah satu komponen utama dalam teknologi AJAX (Asynchronous JavaScript and XML). Objek ini digunakan untuk melakukan pertukaran data antara halaman web dan server di belakang layar (behind the scenes). Dengan demikian, halaman web dapat memperbarui bagian tertentu tanpa harus memuat ulang seluruh halaman.
Proses penggunaan XMLHttpRequest terdiri dari beberapa tahapan, yaitu membuat objek, menentukan fungsi callback, membuka permintaan ke server, dan mengirimkan permintaan tersebut. Setelah server memberikan respons, JavaScript dapat menggunakan data yang diterima untuk memperbarui tampilan halaman.

### The XMLHttpRequest Object
Objek XMLHttpRequest memungkinkan JavaScript berkomunikasi dengan server melalui permintaan HTTP. Objek ini sudah tersedia pada browser modern sehingga dapat digunakan tanpa perlu membuat fitur komunikasi server dari awal.

Keunggulan penggunaannya adalah halaman web dapat mengambil data dari server tanpa mengganggu seluruh tampilan halaman. Misalnya, sebuah halaman dapat mengambil isi file teks kemudian menampilkan hasilnya pada bagian tertentu.

### Create an XMLHttpRequest Object
Langkah pertama adalah membuat objek XMLHttpRequest menggunakan constructor new XMLHttpRequest(). Objek yang dibuat kemudian disimpan ke dalam variabel agar dapat digunakan untuk mengatur dan mengirim permintaan ke server.

Contoh:
```javascript
const xhttp = new XMLHttpRequest();
```

Kode tersebut membuat objek baru bernama xhttp. Objek ini akan digunakan untuk menjalankan proses komunikasi dengan server.

### Define a Callback Function
Callback function merupakan fungsi yang diberikan sebagai parameter kepada fungsi lain. Dalam penggunaan XMLHttpRequest, callback digunakan untuk menentukan tindakan yang akan dijalankan ketika respons dari server sudah diterima.

Callback dapat ditentukan melalui properti onload. Fungsi yang ditempatkan pada properti tersebut akan dijalankan setelah permintaan berhasil menerima respons.

Contoh:
```javascript
xhttp.onload = function() {
  // Kode dijalankan ketika respons diterima
};
```

Pada contoh tersebut, fungsi callback ditempatkan pada properti onload. Ketika respons sudah diterima, kode di dalam fungsi tersebut dapat dijalankan untuk mengolah data.

### Send a Request
Setelah objek dibuat dan callback ditentukan, langkah berikutnya adalah membuka dan mengirim permintaan ke server. Proses ini menggunakan dua metode, yaitu open() dan send().
- open() digunakan untuk menentukan jenis permintaan dan alamat file atau sumber yang ingin diakses.
- send() digunakan untuk mengirimkan permintaan tersebut ke server.
Contoh:
```javascript
const xhttp = new XMLHttpRequest();

xhttp.onload = function() {
  // Mengolah data ketika respons diterima
};

xhttp.open("GET", "ajax_info.txt");
xhttp.send();
```

Pada contoh tersebut, program membuat objek XMLHttpRequest, menentukan callback, kemudian membuka permintaan GET menuju file ajax_info.txt. Setelah itu, metode send() mengirimkan permintaan ke server.

### Access Across Domains
Browser modern membatasi akses data antar-domain untuk alasan keamanan. Artinya, halaman web tidak dapat sembarangan mengambil file dari domain lain melalui XMLHttpRequest.

Pada contoh yang dijelaskan W3Schools, halaman web dan file XML yang ingin dimuat harus berada pada server yang sama. Jika contoh tersebut digunakan pada halaman web sendiri, file yang akan diambil perlu tersedia pada server milik halaman tersebut.

Pembatasan ini membantu mengendalikan pertukaran data antara sumber yang berbeda dan berkaitan dengan kebijakan keamanan browser.

### XMLHttpRequest Object Methods
Objek XMLHttpRequest menyediakan beberapa metode untuk mengatur permintaan, mengirim data, memperoleh informasi header, dan membatalkan proses permintaan.

Beberapa metode yang tersedia antara lain:
- abort(): Membatalkan permintaan yang sedang berlangsung.
- getAllResponseHeaders(): Mengambil seluruh informasi header dari respons.
- getResponseHeader(): Mengambil informasi header tertentu.
- open(): Menentukan jenis permintaan dan alamat tujuan.
- send(): Mengirim permintaan ke server.
- setRequestHeader(): Menambahkan pasangan nama dan nilai pada header permintaan.
Metode open() memiliki beberapa parameter, yaitu metode permintaan, URL, pengaturan asynchronous, nama pengguna, dan kata sandi. Parameter nama pengguna dan kata sandi bersifat opsional.

Jenis permintaan yang dijelaskan pada halaman tersebut meliputi GET dan POST. Metode send() tanpa parameter digunakan untuk permintaan GET, sedangkan send(string) digunakan untuk mengirim data pada permintaan POST.

### XMLHttpRequest Object Properties
Selain metode, objek XMLHttpRequest juga memiliki sejumlah properti untuk memantau proses permintaan dan membaca respons dari server.

Beberapa properti yang dijelaskan meliputi:
- onload: Menentukan callback yang dijalankan ketika respons telah diterima.
- onreadystatechange: Menentukan callback yang dijalankan setiap kali nilai readyState berubah.
- readyState: Menunjukkan tahapan atau status proses permintaan.
- responseText: Mengambil data respons dalam bentuk string.
- responseXML: Mengambil data respons dalam bentuk XML.
- status: Menampilkan kode status HTTP dari permintaan.
- statusText: Menampilkan keterangan dari kode status.
Properti readyState memiliki lima nilai yang menunjukkan tahapan permintaan:

| Nilai | Keterangan |
|---|---|
| 0 | Permintaan belum diinisialisasi. |
| 1 | Koneksi ke server telah dibuat. |
| 2 | Permintaan telah diterima. |
| 3 | Permintaan sedang diproses. |
| 4 | Permintaan selesai dan respons sudah tersedia. |

Sementara itu, properti status menunjukkan hasil permintaan melalui kode HTTP. Contohnya, kode 200 berarti OK, 403 berarti Forbidden, dan 404 berarti Not Found.

### The onload Property
Properti onload digunakan untuk menentukan fungsi callback yang akan dijalankan setelah permintaan menerima respons. Melalui properti ini, data yang diterima dari server dapat digunakan untuk memperbarui bagian tertentu pada halaman web.

Data respons dapat diakses menggunakan this.responseText. Nilai tersebut kemudian dapat dimasukkan ke dalam elemen HTML, misalnya menggunakan innerHTML.

Contoh:
```javascript
xhttp.onload = function() {
  document.getElementById("demo").innerHTML =
    this.responseText;
};

xhttp.open("GET", "ajax_info.txt");
xhttp.send();
```

Pada kode tersebut, setelah server memberikan respons, isi respons diambil menggunakan responseText. Selanjutnya, data ditampilkan pada elemen HTML dengan ID demo.

### Multiple Callback Functions
Jika sebuah website memiliki beberapa tugas AJAX, setiap tugas dapat menggunakan callback yang berbeda. Untuk menghindari penulisan kode permintaan secara berulang, proses pembuatan dan pengiriman XMLHttpRequest dapat ditempatkan dalam satu fungsi umum.

Fungsi tersebut menerima URL dan callback sebagai parameter. Dengan cara ini, satu fungsi dapat digunakan untuk mengakses beberapa sumber data dengan tindakan lanjutan yang berbeda.

Contoh:
```javascript
loadDoc("url-1", myFunction1);
loadDoc("url-2", myFunction2);

function loadDoc(url, cFunction) {
  const xhttp = new XMLHttpRequest();

  xhttp.onload = function() {
    cFunction(this);
  };

  xhttp.open("GET", url);
  xhttp.send();
}
```

Pada contoh tersebut, loadDoc() digunakan untuk menjalankan permintaan AJAX. Fungsi tersebut menerima alamat sumber dan callback yang akan dijalankan ketika respons diterima. myFunction1 dan myFunction2 dapat digunakan untuk menangani hasil dari masing-masing permintaan.

### The onreadystatechange Property
Properti onreadystatechange digunakan untuk menjalankan callback setiap kali nilai readyState berubah. Dengan properti ini, program dapat memantau perkembangan proses permintaan dari awal hingga respons diterima.

Untuk memastikan respons sudah siap, program dapat memeriksa dua kondisi, yaitu readyState bernilai 4 dan status bernilai 200. Jika kedua kondisi terpenuhi, data respons dapat digunakan.

Contoh:
```javascript
function loadDoc() {
  const xhttp = new XMLHttpRequest();

  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("demo").innerHTML =
        this.responseText;
    }
  };

  xhttp.open("GET", "ajax_info.txt");
  xhttp.send();
}
```

Pada contoh tersebut, callback akan memeriksa perubahan status permintaan. Ketika readyState mencapai 4 dan status HTTP menunjukkan 200, respons dari server ditampilkan pada elemen dengan ID demo.

Properti onreadystatechange dapat dipanggil sebanyak empat kali selama perubahan status dari tahap 1 hingga tahap 4.

## Attribute
- XMLHttpRequest(): Membuat objek XMLHttpRequest baru.
- open(): Menentukan metode dan alamat permintaan.
- send(): Mengirim permintaan ke server.
- abort(): Membatalkan permintaan yang sedang berlangsung.
- getAllResponseHeaders(): Mengambil seluruh header respons.
- getResponseHeader(): Mengambil header respons tertentu.
- setRequestHeader(): Menambahkan informasi pada header permintaan.
- onload: Menentukan callback ketika respons diterima.
- onreadystatechange: Menentukan callback ketika status permintaan berubah.
- readyState: Menunjukkan tahapan permintaan.
- responseText: Mengambil respons dalam bentuk string.
- responseXML: Mengambil respons dalam bentuk XML.
- status: Menampilkan kode status HTTP.
- statusText: Menampilkan keterangan status HTTP.

## Example
###  code snipet 1: Membuat Objek XMLHttpRequest
```javascript
const xhttp = new XMLHttpRequest();

console.log(typeof xhttp);
```
**Output:**
```javascript
object
```
**Penjelasan:** Constructor XMLHttpRequest() digunakan untuk membuat objek baru. Objek tersebut disimpan dalam variabel xhttp dan dapat digunakan untuk mengirim permintaan ke server.

###  code snipet 2: Mengirim Permintaan GET
```javascript
const xhttp = new XMLHttpRequest();

xhttp.onload = function() {
  console.log(this.responseText);
};

xhttp.open("GET", "ajax_info.txt");
xhttp.send();
```
**Output:**
Isi teks dari file ajax_info.txt yang dikirimkan oleh server.

**Penjelasan:** Program membuat objek XMLHttpRequest, menentukan callback melalui onload, kemudian mengirim permintaan GET. Setelah respons diterima, isi file ditampilkan menggunakan responseText.

###  code snipet 3: Menampilkan Respons Menggunakan onload
```javascript
const xhttp = new XMLHttpRequest();

xhttp.onload = function() {
  document.getElementById("demo").innerHTML =
    this.responseText;
};

xhttp.open("GET", "ajax_info.txt");
xhttp.send();
```
**Output:**
Isi file ajax_info.txt ditampilkan pada elemen HTML dengan ID demo.

**Penjelasan:** Properti onload menjalankan callback ketika respons diterima. Data yang diperoleh kemudian dimasukkan ke dalam halaman menggunakan innerHTML.

###  code snipet 4: Menggunakan Multiple Callback Functions
```javascript
function loadDoc(url, callback) {
  const xhttp = new XMLHttpRequest();

  xhttp.onload = function() {
    callback(this);
  };

  xhttp.open("GET", url);
  xhttp.send();
}

function showResult(xhttp) {
  console.log(xhttp.responseText);
}

loadDoc("ajax_info.txt", showResult);
```
**Output:**
Isi teks dari file ajax_info.txt ditampilkan pada console.

**Penjelasan:** Fungsi loadDoc() menerima URL dan callback sebagai parameter. Setelah respons diterima, callback showResult() dijalankan untuk menampilkan data.

###  code snipet 5: Memeriksa readyState dan status
```javascript
const xhttp = new XMLHttpRequest();

xhttp.onreadystatechange = function() {
  if (this.readyState == 4 && this.status == 200) {
    console.log(this.responseText);
  }
};

xhttp.open("GET", "ajax_info.txt");
xhttp.send();
```
**Output:**
Isi teks dari file ajax_info.txt ditampilkan setelah permintaan selesai dan status HTTP bernilai 200.

**Penjelasan:** Program memantau perubahan status menggunakan onreadystatechange. Respons hanya ditampilkan ketika readyState bernilai 4 dan status bernilai 200.

## Security and Privacy
Penggunaan XMLHttpRequest memiliki pembatasan akses antar-domain untuk menjaga keamanan pertukaran data. Browser modern membatasi halaman web agar tidak dapat mengambil sumber dari domain lain secara sembarangan. Oleh karena itu, lokasi file dan server perlu diperhatikan ketika melakukan permintaan AJAX.

## Technical Summary
XMLHttpRequest merupakan objek JavaScript yang digunakan untuk bertukar data dengan server tanpa memuat ulang seluruh halaman. Penggunaannya meliputi pembuatan objek, penentuan callback, membuka permintaan melalui open(), dan mengirim permintaan menggunakan send(). Respons dapat ditangani melalui onload atau onreadystatechange, sedangkan data dan statusnya dapat diperiksa menggunakan properti seperti responseText, readyState, dan status.

## Specifications
- Bahasa pemrograman: JavaScript.
- Kategori: JavaScript AJAX.
- Nama objek: XMLHttpRequest.
- Fungsi utama: Pertukaran data antara halaman web dan server.
- Metode permintaan: GET dan POST.
- Metode utama: open() dan send().
- Callback: onload dan onreadystatechange.
- Data respons: responseText dan responseXML.
- Status permintaan: readyState, status, dan statusText.

## Compatibility
| Browser | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Internet Explorer | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |

## Reference
- W3Schools. (n.d.). JavaScript AJAX - The XMLHttp. https://www.w3schools.com/js/js_ajax_http.asp
