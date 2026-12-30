---
date: 2026-12-29T10:42:00+07:00
title: "JavaScript Asynchronous Promises"
group: "JavaScript"
sorts: 231
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Penjelasan mengenai Promise dalam JavaScript untuk mengelola operasi asinkron, menangani hasil, dan mengatur kesalahan."
---

## General

**Promise** adalah objek JavaScript yang mewakili hasil dari suatu proses asinkron yang belum selesai. Promise dapat dianggap sebagai tempat sementara untuk menyimpan hasil yang akan tersedia nanti. Setelah proses selesai, Promise akan memberikan nilai jika berhasil atau informasi kesalahan jika gagal.

Promise berguna ketika program perlu menjalankan pekerjaan yang membutuhkan waktu, seperti mengambil data dari server, membaca berkas, atau menunggu proses tertentu. Dengan Promise, rangkaian proses asinkron dapat ditulis lebih teratur dibandingkan menggunakan banyak callback bertingkat yang sering disebut *callback hell*.

### Status Promise

Sebuah Promise memiliki tiga status:

| Status | Penjelasan |
|---|---|
| `pending` | Proses masih berlangsung dan belum menghasilkan keputusan. |
| `fulfilled` | Proses selesai dengan sukses dan menghasilkan nilai. |
| `rejected` | Proses gagal dan menghasilkan alasan atau objek kesalahan. |

Promise disebut *settled* ketika statusnya sudah berubah menjadi `fulfilled` atau `rejected`. Status Promise yang sudah selesai tidak dapat diubah kembali.

## Attribute

Bagian ini menjelaskan komponen dan metode penting yang digunakan saat bekerja dengan Promise.

| Komponen | Fungsi |
|---|---|
| `Promise()` | Konstruktor untuk membuat Promise baru. |
| `resolve()` | Menandai Promise berhasil dan meneruskan nilai hasil. |
| `reject()` | Menandai Promise gagal dan meneruskan alasan kesalahan. |
| `then()` | Mendaftarkan fungsi yang dijalankan ketika Promise berhasil. Setiap pemanggilan `then()` menghasilkan Promise baru. |
| `catch()` | Mendaftarkan fungsi untuk menangani penolakan atau kesalahan dalam rantai Promise. |
| `finally()` | Menjalankan fungsi setelah Promise selesai, baik berhasil maupun gagal. |
| `fetch()` | API JavaScript yang mengembalikan Promise untuk melakukan permintaan jaringan. |
| Promise chaining | Menghubungkan beberapa proses Promise secara berurutan. |

Konstruktor `Promise` menerima sebuah fungsi dengan dua parameter, yaitu `resolve` dan `reject`. Fungsi tersebut menentukan apakah operasi berhasil atau gagal. Promise hanya dapat diselesaikan satu kali.

Metode `then()` tidak menghentikan jalannya JavaScript sambil menunggu hasil. Metode ini hanya mendaftarkan fungsi yang akan dipanggil ketika hasil tersedia. Jika sebuah langkah memulai proses asinkron berikutnya, Promise dari proses tersebut perlu dikembalikan (`return`) agar urutan rantai tetap benar.

## Example

Berikut lima contoh sederhana dengan situasi yang berbeda dari contoh pada sumber. Setiap contoh dapat dijalankan menggunakan lingkungan JavaScript, seperti browser console atau Node.js.

### code snipet 1

**Mengecek ketersediaan barang menggunakan Promise**

```javascript
const cekStok = new Promise((resolve, reject) => {
  const stokTersedia = true;

  if (stokTersedia) {
    resolve("Barang tersedia");
  } else {
    reject("Stok barang habis");
  }
});

cekStok
  .then((pesan) => console.log(pesan))
  .catch((error) => console.log(error));
```

Contoh ini membuat Promise untuk menentukan apakah barang tersedia. Jika kondisi bernilai `true`, Promise berhasil dan `then()` menampilkan pesan. Jika tidak, `catch()` menangani pesan kegagalan.

### code snipet 2

**Simulasi proses memasak dengan `setTimeout()`**

```javascript
function masakMie() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Mie sudah matang");
    }, 2000);
  });
}

masakMie().then((hasil) => {
  console.log(hasil);
});
```

Promise pada contoh ini baru berhasil setelah dua detik. `setTimeout()` digunakan untuk menyimulasikan pekerjaan yang membutuhkan waktu.

### code snipet 3

**Menangani kegagalan pembayaran**

```javascript
const pembayaran = new Promise((resolve, reject) => {
  const saldoCukup = false;

  if (saldoCukup) {
    resolve("Pembayaran berhasil");
  } else {
    reject(new Error("Saldo tidak mencukupi"));
  }
});

pembayaran
  .then((hasil) => console.log(hasil))
  .catch((error) => console.log(error.message));
```

Contoh ini memperlihatkan penggunaan `reject()` untuk menandai kegagalan. Pesan kesalahan kemudian ditangani melalui `catch()`.

### code snipet 4

**Menghubungkan beberapa proses dengan Promise chaining**

```javascript
function ambilNama() {
  return Promise.resolve("Rani");
}

function buatSalam(nama) {
  return Promise.resolve("Halo, " + nama + "!");
}

ambilNama()
  .then((nama) => buatSalam(nama))
  .then((pesan) => console.log(pesan))
  .catch((error) => console.log(error));
```

Contoh ini menghubungkan dua proses. Hasil dari `ambilNama()` diteruskan ke `buatSalam()`, kemudian hasil akhirnya ditampilkan. Setiap proses mengembalikan Promise agar rantai berjalan sesuai urutan.

### code snipet 5

**Menjalankan tindakan akhir dengan `finally()`**

```javascript
const prosesUnggah = new Promise((resolve) => {
  setTimeout(() => {
    resolve("File berhasil diunggah");
  }, 1000);
});

prosesUnggah
  .then((pesan) => console.log(pesan))
  .catch((error) => console.log(error))
  .finally(() => console.log("Proses unggah selesai"));
```

Metode `finally()` akan dijalankan setelah Promise selesai, terlepas dari apakah proses berhasil atau gagal. Metode ini cocok untuk tindakan penutup, misalnya menyembunyikan indikator proses.

## Security and Privacy

Promise merupakan mekanisme pengaturan alur asinkron, bukan fitur keamanan atau enkripsi. Penggunaannya tetap perlu memperhatikan hal-hal berikut:

- Tangani penolakan Promise menggunakan `catch()` agar kegagalan tidak terabaikan.
- Jangan menampilkan token, kata sandi, atau data pribadi dalam pesan kesalahan maupun log yang dapat diakses publik.
- Saat menggunakan `fetch()`, periksa properti `response.ok` karena respons HTTP seperti 404 atau 500 tidak otomatis membuat Promise `fetch()` menjadi rejected.
- Validasi data yang diterima dari server sebelum digunakan atau ditampilkan.
- Hindari memasukkan data dari sumber tidak tepercaya ke halaman tanpa proses sanitasi yang sesuai.
- Gunakan HTTPS ketika mengirim atau menerima data melalui jaringan.

## Technical Summary

Promise membantu mengelola operasi asinkron dengan menyediakan hasil yang dapat diproses setelah pekerjaan selesai. Alur umumnya adalah membuat atau menerima Promise, menangani hasil sukses dengan `then()`, menangani kegagalan dengan `catch()`, dan menjalankan proses penutup melalui `finally()` jika diperlukan.

Promise juga mendukung *chaining*. Karena `then()` menghasilkan Promise baru, beberapa langkah dapat disusun secara berurutan. Jika callback di dalam `then()` menjalankan operasi asinkron lain, Promise dari operasi tersebut sebaiknya dikembalikan agar langkah berikutnya menunggu hasil yang benar.

Promise tidak membuat JavaScript berhenti bekerja sampai operasi selesai. JavaScript tetap menjalankan tugas lain, sedangkan callback Promise dijadwalkan untuk dijalankan setelah tugas saat ini selesai melalui mekanisme Event Loop.

Pola dasar:

```javascript
const tugas = new Promise((resolve, reject) => {
  // Jalankan pekerjaan asinkron
  const berhasil = true;

  if (berhasil) {
    resolve("Berhasil");
  } else {
    reject(new Error("Terjadi kesalahan"));
  }
});

tugas
  .then((hasil) => console.log(hasil))
  .catch((error) => console.error(error.message))
  .finally(() => console.log("Selesai"));
```

## Spesifications

| Aspek | Keterangan |
|---|---|
| Teknologi | JavaScript (ECMAScript) |
| Konsep utama | Pemrograman asinkron |
| Representasi | Objek `Promise` |
| Status | `pending`, `fulfilled`, `rejected` |
| Pembuatan | Konstruktor `new Promise()` atau API yang mengembalikan Promise |
| Penanganan sukses | `then()` |
| Penanganan kesalahan | `catch()` |
| Tindakan akhir | `finally()` |
| Penggunaan umum | Permintaan jaringan, timer, pemrosesan data asinkron, dan operasi berbasis API |

## Compability

Promise merupakan fitur standar JavaScript modern dan didukung oleh browser modern serta lingkungan JavaScript seperti Node.js. Untuk lingkungan lama yang belum mendukung Promise secara bawaan, diperlukan *polyfill* atau lingkungan yang lebih baru.

| Lingkungan / Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| Browser modern | Didukung | Promise tersedia pada browser modern. |
| Google Chrome | Didukung | Mendukung Promise dan metode dasarnya. |
| Mozilla Firefox | Didukung | Mendukung Promise dan metode dasarnya. |
| Microsoft Edge | Didukung | Mendukung Promise dan metode dasarnya. |
| Safari | Didukung | Mendukung Promise pada versi modern. |
| Node.js | Didukung | Promise tersedia untuk aplikasi JavaScript di sisi server. |
| Browser lama | Bergantung versi | Mungkin memerlukan polyfill agar Promise dapat digunakan. |

## Reference

W3Schools. (n.d). PHP file open/read. https://www.w3scholls.com/php/php_file_open.asp
