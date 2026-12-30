---
date: 2026-12-29T09:00:00+07:00
title: "Async Event Loop"
group: "JS"
sorts: 226
terms: "programming"
owner: 
- "Bella Safana Azzahra"
description: "An explanation of the JavaScript Asynchronous Event Loop, including task execution, asynchronous operations, task queues, microtask queues, timers, and promises."
---

## General

Asynchronous Event Loop merupakan mekanisme dalam JavaScript yang mengatur jalannya kode secara berurutan dan menangani proses asynchronous. JavaScript pada dasarnya menjalankan satu tugas pada satu waktu. Artinya, ketika suatu fungsi sedang diproses, kode JavaScript lainnya harus menunggu sampai tugas tersebut selesai.

Namun, JavaScript juga dapat menangani berbagai aktivitas yang membutuhkan waktu, seperti timer, permintaan jaringan, klik pengguna, dan proses pemuatan file. Aktivitas tersebut tidak harus menghentikan seluruh jalannya program karena browser dapat menangani proses asynchronous sambil JavaScript melanjutkan pekerjaan lainnya.

Mekanisme yang mengatur proses tersebut disebut **Event Loop**. Event Loop bertugas memeriksa apakah JavaScript masih menjalankan tugas. Ketika tugas saat ini selesai, Event Loop membantu menjalankan pekerjaan berikutnya yang sudah menunggu dalam antrean.

Event Loop juga menjelaskan beberapa perilaku JavaScript, seperti mengapa `setTimeout()` dengan waktu 0 milidetik tidak langsung dijalankan, mengapa Promise dapat diproses sebelum timer, dan mengapa perulangan yang terlalu lama dapat membuat halaman web tidak merespons.

Dengan adanya Event Loop, JavaScript dapat mengelola berbagai aktivitas asynchronous secara teratur tanpa harus menjalankan semuanya secara bersamaan.

## Attribute

Beberapa komponen dan karakteristik penting dalam mekanisme Asynchronous Event Loop adalah:

1. **Call Stack:** Tempat penyimpanan sementara fungsi atau kode yang sedang dijalankan. JavaScript memproses fungsi melalui mekanisme ini secara berurutan.
2. **Event Loop:** Mekanisme yang memeriksa apakah Call Stack sudah kosong dan mengatur kapan tugas berikutnya dapat dijalankan.
3. **Task Queue:** Antrean yang berisi tugas seperti callback dari `setTimeout()`, `setInterval()`, dan event pengguna.
4. **Microtask Queue:** Antrean khusus untuk pekerjaan asynchronous dengan prioritas lebih tinggi, seperti callback Promise dan kelanjutan proses `await`.
5. **setTimeout():** Fungsi yang menjadwalkan callback agar dijalankan setelah waktu tertentu. Waktu tersebut bukan jaminan bahwa callback langsung dieksekusi.
6. **setInterval():** Fungsi yang menjadwalkan callback untuk dijalankan secara berulang berdasarkan interval waktu.
7. **Promise:** Objek yang digunakan untuk menangani hasil proses asynchronous, baik berhasil maupun gagal.
8. **Promise.then():** Metode untuk menjalankan callback ketika Promise berhasil diselesaikan.
9. **Promise.catch():** Metode untuk menangani kesalahan atau penolakan pada Promise.
10. **async/await:** Sintaks yang mempermudah penulisan dan pengelolaan kode asynchronous.
11. **Callback:** Fungsi yang diberikan kepada fungsi lain untuk dijalankan pada waktu tertentu.
12. **Rendering Browser:** Proses browser memperbarui tampilan halaman setelah pekerjaan JavaScript memberikan kesempatan kepada browser untuk melakukan rendering.

Task Queue dan Microtask Queue memiliki perbedaan dalam prioritas pemrosesan. Setelah suatu tugas selesai, JavaScript akan memproses microtask yang menunggu sebelum melanjutkan ke tugas berikutnya dari Task Queue.

## Example

### code snipet 1 – Eksekusi Kode Secara Berurutan

JavaScript menjalankan kode berdasarkan urutan perintah yang diberikan. Fungsi yang dipanggil lebih dahulu akan dijalankan sebelum fungsi berikutnya.

**Code:**

```javascript
function langkah1() {
    console.log("Langkah 1");
}

function langkah2() {
    console.log("Langkah 2");
}

langkah1();
langkah2();
```

**Output:**

```text
Langkah 1
Langkah 2
```

**Penjelasan:**

Fungsi `langkah1()` dipanggil terlebih dahulu sehingga tulisan "Langkah 1" ditampilkan. Setelah fungsi tersebut selesai, JavaScript melanjutkan ke `langkah2()` dan menampilkan "Langkah 2". Contoh ini menunjukkan bahwa JavaScript menjalankan tugas secara berurutan.

### code snipet 2 – Menggunakan setTimeout()

`setTimeout()` digunakan untuk menjadwalkan suatu fungsi agar dijalankan setelah waktu tertentu. Meskipun waktu yang diberikan adalah 0 milidetik, callback tetap harus menunggu sampai kode yang sedang berjalan selesai.

**Code:**

```javascript
console.log("A");

setTimeout(function() {
    console.log("B");
}, 0);

console.log("C");
```

**Output:**

```text
A
C
B
```

**Penjelasan:**

Tulisan "A" ditampilkan terlebih dahulu. Selanjutnya, `setTimeout()` menjadwalkan callback untuk dijalankan kemudian. JavaScript tidak langsung menjalankan callback tersebut karena masih ada perintah berikutnya, yaitu menampilkan "C". Setelah tugas utama selesai, callback dari `setTimeout()` dijalankan sehingga tulisan "B" muncul terakhir.

### code snipet 3 – Menggunakan Promise

Promise memiliki antrean Microtask Queue. Callback yang dijalankan melalui `Promise.then()` akan diproses setelah kode utama selesai, tetapi sebelum callback timer dari Task Queue.

**Code:**

```javascript
console.log("Mulai");

Promise.resolve().then(function() {
    console.log("Promise dijalankan");
});

console.log("Selesai");
```

**Output:**

```text
Mulai
Selesai
Promise dijalankan
```

**Penjelasan:**

Perintah pertama menampilkan "Mulai". Kemudian, `Promise.resolve()` membuat Promise yang langsung berstatus fulfilled dan menjadwalkan callback melalui `.then()`. JavaScript tetap menjalankan perintah berikutnya sehingga "Selesai" ditampilkan terlebih dahulu. Setelah kode utama selesai, callback Promise diproses dan menampilkan "Promise dijalankan".

### code snipet 4 – Perbedaan Task Queue dan Microtask Queue

Contoh berikut memperlihatkan perbedaan urutan eksekusi antara `setTimeout()` dan Promise. Callback Promise diproses lebih dahulu daripada callback timer karena menggunakan Microtask Queue.

**Code:**

```javascript
console.log("A");

setTimeout(function() {
    console.log("B - Timer");
}, 0);

Promise.resolve().then(function() {
    console.log("C - Promise");
});

console.log("D");
```

**Output:**

```text
A
D
C - Promise
B - Timer
```

**Penjelasan:**

JavaScript menjalankan perintah utama terlebih dahulu, yaitu menampilkan "A" dan "D". Setelah itu, Microtask Queue diproses sehingga callback Promise menampilkan "C - Promise". Berikutnya, callback `setTimeout()` dari Task Queue dijalankan dan menampilkan "B - Timer". Contoh ini menunjukkan bahwa microtask diproses sebelum task berikutnya.

### code snipet 5 – Menggunakan Async dan Await

`async` dan `await` digunakan untuk mengelola proses asynchronous dengan penulisan yang lebih sederhana. Ketika JavaScript menemukan `await`, proses dalam fungsi tersebut akan berhenti sementara sampai Promise selesai, tetapi tidak menghentikan keseluruhan program.

**Code:**

```javascript
async function tampilkanPesan() {
    console.log("Proses dimulai");

    await Promise.resolve();

    console.log("Proses selesai");
}

console.log("A");

tampilkanPesan();

console.log("B");
```

**Output:**

```text
A
Proses dimulai
B
Proses selesai
```

**Penjelasan:**

Perintah pertama menampilkan "A". Setelah itu, fungsi `tampilkanPesan()` dijalankan dan menampilkan "Proses dimulai". Ketika mencapai `await`, kelanjutan fungsi dijadwalkan sebagai microtask setelah Promise selesai. JavaScript kemudian melanjutkan kode utama dan menampilkan "B". Setelah kode utama selesai, fungsi dilanjutkan sehingga "Proses selesai" muncul terakhir.

## Security and Privacy

Penggunaan Asynchronous Event Loop perlu memperhatikan keamanan dan kestabilan aplikasi. Proses asynchronous dapat melibatkan permintaan jaringan, data pengguna, serta berbagai aktivitas yang berjalan di belakang layar. Oleh karena itu, pengelolaannya harus dilakukan dengan tepat.

Beberapa hal yang perlu diperhatikan adalah:

1. **Validasi Data:** Data yang diterima melalui permintaan jaringan atau masukan pengguna harus diperiksa sebelum digunakan.
2. **Penanganan Kesalahan:** Promise sebaiknya dilengkapi dengan `catch()` atau menggunakan `try...catch` pada `async/await` agar kesalahan proses dapat ditangani.
3. **Menghindari Blocking:** Hindari menjalankan perulangan atau proses berat terlalu lama pada thread utama karena dapat membuat halaman web tidak merespons.
4. **Pengelolaan Permintaan Jaringan:** Pastikan komunikasi dengan server menggunakan koneksi yang aman dan data sensitif tidak dikirim secara sembarangan.
5. **Penggunaan Timer:** Timer perlu dikelola dengan baik agar tidak menjalankan proses berulang yang tidak diperlukan.
6. **Perlindungan Data Pengguna:** Informasi pribadi tidak boleh ditampilkan atau dibagikan tanpa izin dan kebutuhan yang jelas.

Penerapan langkah tersebut dapat membantu menjaga aplikasi tetap responsif, mengurangi kesalahan, dan melindungi informasi pengguna.

## Technical Summary

Secara teknis, Asynchronous Event Loop mengatur urutan pelaksanaan kode JavaScript melalui beberapa komponen yang saling berhubungan.

Beberapa hal teknis yang perlu diketahui:

- JavaScript menjalankan satu tugas pada satu waktu melalui Call Stack.
- Browser menangani pekerjaan asynchronous seperti timer, permintaan jaringan, dan event pengguna.
- Callback asynchronous akan menunggu sampai dapat dijalankan.
- Event Loop memeriksa kondisi Call Stack dan mengatur pemrosesan tugas berikutnya.
- Task Queue menyimpan callback timer dan event tertentu.
- Microtask Queue menyimpan callback Promise dan kelanjutan proses `await`.
- Microtask diproses setelah tugas saat ini selesai dan sebelum task berikutnya dijalankan.
- `setTimeout()` dengan nilai 0 tidak berarti callback langsung dijalankan.
- Promise callback umumnya diproses sebelum callback timer yang sudah menunggu.
- Proses JavaScript yang terlalu lama dapat menghambat event lain dan pembaruan tampilan browser.
- Perubahan DOM dapat terjadi sebelum perubahan tersebut terlihat pada layar karena browser masih perlu melakukan rendering.

Dengan memahami mekanisme tersebut, pengembang dapat mengatur proses asynchronous dengan lebih baik dan menghindari kesalahan urutan eksekusi program.

## Spesifications

Spesifikasi teknis Asynchronous Event Loop meliputi:

1. **Nama Teknologi:** JavaScript Asynchronous Event Loop.
2. **Bahasa Pemrograman:** JavaScript.
3. **Fungsi Utama:** Mengatur pelaksanaan tugas synchronous dan asynchronous.
4. **Call Stack:** Mengelola fungsi yang sedang dijalankan.
5. **Task Queue:** Menyimpan tugas seperti callback timer dan event.
6. **Microtask Queue:** Menyimpan pekerjaan seperti callback Promise dan kelanjutan `await`.
7. **Event Loop:** Mengatur perpindahan proses dari antrean menuju pelaksanaan tugas berikutnya.
8. **Fungsi Asynchronous:** Mendukung penggunaan `setTimeout()`, `setInterval()`, Promise, dan `async/await`.
9. **Lingkungan Eksekusi:** Berjalan pada lingkungan JavaScript seperti browser dan Node.js, dengan mekanisme event loop yang memiliki detail implementasi berbeda.
10. **Pengelolaan Eksekusi:** Memastikan tugas dijalankan sesuai urutan dan prioritas antreannya.

## Compability

Asynchronous Event Loop merupakan bagian penting dari lingkungan JavaScript modern. Mekanisme ini dapat digunakan pada berbagai browser dan lingkungan JavaScript, seperti Node.js. Namun, detail pengelolaan event loop pada browser dan Node.js tidak sepenuhnya sama.

| Teknologi atau Lingkungan | Kompatibilitas |
|---|---|
| Google Chrome | Mendukung JavaScript Event Loop |
| Mozilla Firefox | Mendukung JavaScript Event Loop |
| Microsoft Edge | Mendukung JavaScript Event Loop |
| Safari | Mendukung JavaScript Event Loop |
| Opera | Mendukung JavaScript Event Loop |
| Node.js | Mendukung pemrosesan asynchronous dengan event loop tersendiri |

Pada browser, Event Loop bekerja bersama fasilitas browser untuk menangani timer, event pengguna, permintaan jaringan, dan rendering halaman. Sementara itu, Node.js memiliki event loop yang digunakan untuk menangani operasi asynchronous pada lingkungan server.

Sebagian besar fitur yang digunakan dalam contoh, seperti `setTimeout()`, Promise, dan `async/await`, tersedia pada lingkungan JavaScript modern. Meskipun demikian, urutan serta mekanisme pemrosesan tugas tertentu dapat berbeda berdasarkan lingkungan eksekusinya.

## Reference

W3Schools. (n.d.). *JavaScript asynchronous event loop*. https://www.w3schools.com/js/js_async_event_loop.asp
