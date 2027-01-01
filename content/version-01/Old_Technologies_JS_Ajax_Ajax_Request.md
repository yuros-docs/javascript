---
date: 2026-12-29T19:00:00+07:00
title: JavaScript AJAX Request
group: javascript
sorts: 319
terms: programing
owner: Ammadhita Aurelia Putri
description: An explanation of how to send data requests to a server using XMLHttpRequest, covering GET and POST methods, asynchronous and synchronous requests, and the sending of HTTP headers.
---

## General

AJAX (*Asynchronous JavaScript and XML*) merupakan teknik yang memungkinkan JavaScript meminta data dari server tanpa harus memuat ulang seluruh halaman web. Dalam proses ini, objek `XMLHttpRequest` digunakan untuk mengirim permintaan dan memperoleh data dari server.

Untuk mengirim permintaan, objek `XMLHttpRequest` menggunakan dua metode utama, yaitu `open()` dan `send()`. Metode `open()` digunakan untuk menentukan jenis permintaan, alamat tujuan, dan apakah permintaan dilakukan secara asynchronous atau synchronous. Sementara itu, metode `send()` digunakan untuk mengirimkan permintaan ke server.

Permintaan AJAX dapat menggunakan metode GET atau POST. GET biasanya lebih sederhana dan cepat, sedangkan POST lebih sesuai untuk mengirim data dalam jumlah besar, memperbarui informasi pada server, atau mengirim masukan dari pengguna.

## Attribute

Beberapa komponen penting dalam mengirim permintaan AJAX menggunakan `XMLHttpRequest` adalah:

- **`XMLHttpRequest`:** Objek JavaScript yang digunakan untuk mengirim permintaan data ke server.
- **`open(method, url, async)`:** Metode untuk menentukan jenis permintaan, alamat file pada server, dan cara permintaan dijalankan.
- **`method`:** Menentukan jenis permintaan yang digunakan, yaitu GET atau POST.
- **`url`:** Menentukan alamat file atau lokasi tujuan pada server.
- **`async`:** Menentukan apakah permintaan dijalankan secara asynchronous (`true`) atau synchronous (`false`).
- **`send()`:** Mengirim permintaan ke server, biasanya digunakan pada metode GET.
- **`send(string)`:** Mengirimkan data berbentuk string ke server, biasanya digunakan pada metode POST.
- **`setRequestHeader(header, value)`:** Menambahkan HTTP header pada permintaan, misalnya untuk menentukan jenis data yang dikirim.

### Asynchronous dan Synchronous

Permintaan asynchronous menggunakan nilai `true` pada parameter `async`. Dengan cara ini, JavaScript tidak perlu berhenti menunggu jawaban dari server. Program dapat menjalankan kode lainnya sambil menunggu respons, kemudian memproses hasilnya setelah tersedia.

Nilai default dari parameter `async` adalah `true`, sehingga parameter ketiga pada `open()` sebenarnya dapat dihilangkan.

Sebaliknya, permintaan synchronous menggunakan nilai `false`. Cara ini membuat JavaScript berhenti sementara sampai server memberikan respons. Jika server lambat atau sedang sibuk, aplikasi dapat terlihat macet. Oleh karena itu, penggunaan synchronous request tidak disarankan.

### GET dan POST

GET merupakan metode permintaan yang lebih sederhana dan cepat dibandingkan POST. Metode ini dapat digunakan dalam sebagian besar kebutuhan pengambilan data.

Namun, POST lebih sesuai digunakan ketika:

- Memperbarui file atau database pada server sehingga hasil cache tidak digunakan.
- Mengirimkan data dalam jumlah besar.
- Mengirimkan masukan pengguna yang mungkin berisi karakter tertentu, karena POST lebih kuat dan aman dibandingkan GET untuk kebutuhan tersebut.

### GET Requests

Permintaan GET digunakan untuk meminta data dari server. Informasi tambahan dapat disertakan langsung pada alamat URL menggunakan tanda tanya (`?`) dan pasangan nama serta nilai.

Contohnya:

```javascript
xhttp.open("GET", "demo_get2.asp?fname=Henry&lname=Ford");
xhttp.send();
```

Untuk menghindari hasil dari cache, alamat URL dapat ditambahkan nilai unik menggunakan `Math.random()`.

### POST Requests

POST digunakan untuk mengirimkan data ke server. Jika data dikirim seperti formulir HTML, programmer dapat menambahkan HTTP header menggunakan `setRequestHeader()`, kemudian memasukkan data yang akan dikirim melalui metode `send()`.

Contohnya:

```javascript
xhttp.open("POST", "ajax_test.asp");
xhttp.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
xhttp.send("fname=Henry&lname=Ford");
```

### Synchronous Request

Permintaan synchronous dilakukan dengan memberikan nilai `false` pada parameter ketiga metode `open()`. Setelah permintaan dikirim menggunakan `send()`, JavaScript akan menunggu sampai proses dari server selesai.

Karena program menunggu respons secara langsung, hasilnya dapat dibaca tanpa menggunakan fungsi `onreadystatechange`. Meskipun demikian, penggunaan synchronous request tidak dianjurkan karena dapat menghentikan sementara proses JavaScript.

## Example

### Code Snippet 1 – Mengirim Permintaan GET Sederhana

Contoh berikut menunjukkan cara mengirim permintaan GET ke file yang berada pada server. Metode `open()` digunakan untuk menentukan jenis permintaan dan alamat tujuan, sedangkan `send()` digunakan untuk mengirimkannya.

```javascript
const xhttp = new XMLHttpRequest();

xhttp.open("GET", "demo_get.asp", true);
xhttp.send();
```

**Output:**

```text
Permintaan GET dikirim ke:
demo_get.asp

Respons:
Menunggu jawaban dari server.
```

Hasil respons bergantung pada data yang diberikan oleh server.

### Code Snippet 2 – Menghindari Hasil dari Cache

Permintaan GET dapat menghasilkan data dari cache. Untuk menghindarinya, alamat URL dapat ditambahkan nilai unik menggunakan `Math.random()`.

```javascript
const xhttp = new XMLHttpRequest();

xhttp.open(
  "GET",
  "demo_get.asp?t=" + Math.random(),
  true
);

xhttp.send();
```

**Output:**

```text
Permintaan GET dikirim ke URL:
demo_get.asp?t=0.123456789
```

Angka yang dihasilkan oleh `Math.random()` dapat berbeda setiap kali program dijalankan.

### Code Snippet 3 – Mengirim Data Menggunakan GET

Informasi dapat dikirim melalui metode GET dengan menambahkan pasangan nama dan nilai langsung pada URL.

```javascript
const xhttp = new XMLHttpRequest();

xhttp.open(
  "GET",
  "demo_get2.asp?fname=Henry&lname=Ford",
  true
);

xhttp.send();
```

**Output:**

```text
Permintaan GET dikirim dengan data:
fname=Henry
lname=Ford
```

Data nama depan dan nama belakang disertakan pada alamat URL agar dapat diterima oleh server.

### Code Snippet 4 – Mengirim Data Menggunakan POST

Metode POST dapat digunakan untuk mengirimkan data ke server. Contoh berikut menggunakan `setRequestHeader()` untuk menentukan jenis data yang dikirimkan.

```javascript
const xhttp = new XMLHttpRequest();

xhttp.open("POST", "ajax_test.asp", true);

xhttp.setRequestHeader(
  "Content-type",
  "application/x-www-form-urlencoded"
);

xhttp.send("fname=Henry&lname=Ford");
```

**Output:**

```text
Permintaan POST dikirim ke:
ajax_test.asp

Data yang dikirim:
fname=Henry
lname=Ford

Content-type:
application/x-www-form-urlencoded
```

Data dikirim melalui metode `send()` setelah jenis konten permintaan ditentukan menggunakan `setRequestHeader()`.

### Code Snippet 5 – Mengirim Permintaan Synchronous

Contoh berikut memperlihatkan penggunaan permintaan synchronous dengan memberikan nilai `false` pada parameter ketiga `open()`. Setelah server memberikan respons, teks hasil permintaan dapat dimasukkan ke dalam elemen HTML.

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
const xhttp = new XMLHttpRequest();

xhttp.open("GET", "ajax_info.txt", false);
xhttp.send();

document.getElementById("demo").innerHTML =
  xhttp.responseText;
</script>

</body>
</html>
```

**Output:**

```text
Isi file ajax_info.txt ditampilkan
pada elemen dengan id "demo".
```

Program akan menunggu sampai server memberikan respons sebelum menampilkan isi file. Karena proses ini menghentikan sementara eksekusi JavaScript, permintaan synchronous tidak disarankan untuk penggunaan umum.

## Security and Privacy

Dalam mengirim data melalui AJAX, gunakan metode POST untuk pengiriman masukan pengguna dan hindari mengirimkan informasi rahasia melalui URL karena data pada GET dapat terlihat pada alamat permintaan.

## Technical Summary

AJAX menggunakan objek `XMLHttpRequest` untuk mengirim permintaan data dari JavaScript ke server. Proses pengiriman dilakukan melalui metode `open()` dan `send()`, dengan pilihan jenis permintaan GET atau POST. Permintaan asynchronous memungkinkan JavaScript menjalankan kode lain sambil menunggu respons server, sedangkan synchronous membuat program berhenti sementara hingga respons diterima. Pengiriman data POST dapat dilengkapi HTTP header menggunakan `setRequestHeader()`.

## Spesifications

| Komponen | Keterangan |
|---|---|
| `XMLHttpRequest` | Objek untuk mengirim permintaan data ke server. |
| `open()` | Menentukan metode, URL, dan jenis proses permintaan. |
| `send()` | Mengirim permintaan ke server. |
| `send(string)` | Mengirimkan data berbentuk string melalui POST. |
| `method` | Menentukan jenis permintaan GET atau POST. |
| `url` | Menentukan alamat file atau lokasi tujuan pada server. |
| `async` | Menentukan proses asynchronous (`true`) atau synchronous (`false`). |
| `setRequestHeader()` | Menambahkan HTTP header pada permintaan. |
| `Math.random()` | Menghasilkan nilai acak yang dapat digunakan sebagai ID unik pada URL. |
| `responseText` | Digunakan untuk membaca teks hasil respons dari server. |

## Compability

| Jenis Permintaan | Karakteristik |
|---|---|
| GET | Lebih sederhana dan cepat, serta cocok untuk sebagian besar permintaan data. |
| POST | Cocok untuk mengirim data dalam jumlah besar, memperbarui informasi, dan mengirim masukan pengguna. |
| Asynchronous (`true`) | JavaScript dapat menjalankan kode lain sambil menunggu respons server. |
| Synchronous (`false`) | JavaScript menunggu sampai server memberikan respons sebelum melanjutkan proses. |
| `send()` | Digunakan untuk mengirim permintaan GET. |
| `send(string)` | Digunakan untuk mengirim data melalui POST. |

Permintaan asynchronous lebih disarankan karena tidak menghentikan proses JavaScript ketika menunggu respons. Sebaliknya, synchronous request tidak direkomendasikan karena dapat membuat aplikasi berhenti sementara, terutama ketika server lambat atau sibuk.

## Reference

W3Schools. (n.d.). *AJAX XMLHttpRequest*. https://www.w3schools.com/js/js_ajax_http_send.asp
