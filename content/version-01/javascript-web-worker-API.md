---
date: 2026-12-27 11:37:00 +0700
title: JavaScript Web Worker API
group: JS Web API
sorts: 2
terms: Programming, javascript, web workers
owner: Shofi Naqiyya Zahida
description: About JavaScript web workers API to allow code running behind without bothering web page activity.
---
## General
JavaScript Web Workers API adalah fitur JavaScript yang memungkinkan kode berjalan di latar belakang tanpa mengganggu aktivitas halaman web. Misalnya, ketika program sedang melakukan perhitungan yang berat, pengguna tetap bisa menggunakan halaman web seperti biasa.

Web Worker membantu menjalankan tugas JavaScript di latar belakang agar halaman web tidak mudah macet atau lambat.
## Attributes
### 1. Memeriksa Dukungan Browser
Sebelum menggunakan Web Worker, kita perlu memeriksa apakah browser mendukung fitur tersebut.
```
if (typeof(Worker) !== "undefined") {
    // Web Worker didukung
} else {
    // Web Worker tidak didukung
}
```
### 2. Membuat File Web Worker
Web Worker dibuat dalam file JavaScript terpisah, seperti `demo_workers.js`.
```
let i = 0;

function timedCount() {
    i++;
    postMessage(i);
    setTimeout(timedCount, 500);
}

timedCount();
```
postMessage() digunakan untuk mengirim pesan atau hasil dari Web Worker ke halaman utama.
### 3. Membuat Web Worker Object
Untuk menjalankan Web Worker, kita perlu membuat objek menggunakan `new Worker()`.
```
if (typeof(w) == "undefined") {
    w = new Worker("demo_workers.js");
}
```
### 4. Menerima Pesan dari Web Worker
Pesan yang dikirim oleh Web Worker dapat diterima menggunakan `onmessage`.
```
w.onmessage = function(event) {
    document.getElementById("result").innerHTML = event.data;
};
```
`event.data` digunakan untuk mengambil data yang dikirim oleh Web Worker.
### 5. Menghentikan Web Worker
Web Worker dapat dihentikan menggunakan fungsi `terminate()` agar tidak terus berjalan dan menggunakan sumber daya komputer.
```
w.terminate();
```
### 6. Menggunakan Kembali Web Worker
Setelah dihentikan, variabel Web Worker dapat diatur menjadi undefined.
```
w = undefined;
```
### 7. Web Workers dan DOM
Web Worker tidak bisa mengakses beberapa objek halaman web secara langsung, seperti:

- window

- document

- parent

## Example
### Code snippet 1 - Memeriksa Dukungan
```
if (typeof(Worker) !== "undefined") {
    // web Worker didukung
} else {
    // web Worker tidak didukung
}
```
### Code snippet 2 - Membuat Web Worker
```
let i = 0;

function timedCount() {
    i++;
    postMessage(i);
    setTimeout(timedCount, 1000);
}

timedCount();
```
### Code snippet 3 - Membuat Worker Object
```
if (typeof(w) == "undefined") {
    w = new Worker("hitung.js");
}
```
### COde snippet 4 - Menerima Pesan
```
w.onmessage = function(event) {
    document.getElementById("hasil").innerHTML = event.data;
};
```
### Code snippet 5 - Menghentikan Web Worker
```
w.terminate();
w = undefined;
```
## Security and Privacy
JavaScript Web Workers API memiliki beberapa aspek keamanan dan privasi yang perlu diperhatikan dalam penggunaannya.

- Script Security: File JavaScript yang dijalankan melalui Web Worker harus berasal dari sumber yang tepercaya.
- Same-Origin Policy: URL script Web Worker umumnya harus berasal dari origin yang sama dengan halaman pembuatnya, kecuali penggunaan URL khusus seperti `blob:`.
- Content Security Policy (CSP): Direktif `worker-src` dapat digunakan untuk membatasi sumber script yang boleh dijalankan sebagai Web Worker.
- Data Communication: Pertukaran data antara halaman utama dan Web Worker dilakukan melalui mekanisme pesan menggunakan `postMessage()`.
- Data Protection: Data yang dikirim melalui mekanisme pesan umumnya disalin melalui structured cloning, bukan dibagikan sebagai objek yang sama.

Pengembang perlu menghindari penggunaan URL script dari sumber yang tidak tepercaya karena dapat menimbulkan risiko keamanan, termasuk Cross-Site Scripting (XSS).
## Technical Summary
JavaScript Web Workers API memungkinkan kode JavaScript berjalan di latar belakang tanpa mengganggu aktivitas halaman web. Fitur ini menggunakan `new Worker()` untuk membuat Worker Object, `postMessage()` untuk mengirim pesan, `onmessage` untuk menerima pesan, dan `terminate()` untuk menghentikan Worker.
## Spesifications
Spesifikasi teknologi yang digunakan meliputi:
## Compability
| Component | Compatibility |
|:---|:---|
| Google Chrome | Mendukung Web Workers. |
| Mozilla Firefox | Mendukung Web Workers. |
| Microsoft Edge | Mendukung Web Workers. |
| Safari | Mendukung Web Workers. |
| Opera | Mendukung Web Workers. |
| JavaScript | Menggunakan JavaScript untuk menjalankan kode di background thread. |
| HTML5 | Web Workers merupakan bagian dari teknologi web modern. |
| Web Browser | Dukungan dapat diperiksa menggunakan objek `Worker`. |

- Programming Language: JavaScript.
- Web API: Web Workers API.
- Interface: `Worker`.
- Worker Constructor: `new Worker()`.
- Message Communication: Menggunakan `postMessage()` dan `onmessage`.
- Worker Termination: Menggunakan `terminate()`.
- Execution Context: Berjalan pada background thread yang terpisah dari main thread.
- DOM Access: Tidak dapat mengakses DOM secara langsung.
- Data Transfer: Menggunakan structured cloning untuk pertukaran data.
- Standard: HTML Living Standard.

## Reference
W3schools. (n.d.). _JS web worker API._ [W3schools.](https://www.w3schools.com/js/js_api_web_workers.asp) 

Mozilla. (n.d.). _Web Workers API_. [MDN Web Docs.](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)

Mozilla. (n.d.). _Using Web Workers_. [MDN Web Docs.](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers)

Mozilla. (n.d.). _Worker: Worker() constructor_. [MDN Web Docs.](https://developer.mozilla.org/en-US/docs/Web/API/Worker/Worker)

WHATWG. (n.d.). _HTML Living Standard_. [WHATWG.](https://html.spec.whatwg.org/)
