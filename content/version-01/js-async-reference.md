---
date: 2026-12-29T18:59:00+07:00
title: "JavaScript Async Reference"
group: "JavaScript"
sorts: 232
terms: "programing"
owner: "Annisa Salsabila"
description: "Constructors, status, instance methods, static methods, method comparisons, and browser support for Promises"
---

## General
Objek `Promise` di dalam JavaScript merepresentasikan keberhasilan atau kegagalan suatu operasi asinkron.
### Promise Overview
| Tipe | Anggota (*Members*) |
| :--- | :--- |
| Constructor | `new Promise()` |
| Instance methods | `then()`, `catch()`, `finally()` |
| Static methods | `Promise.resolve()`, `Promise.reject()`, `Promise.all()`, `Promise.allSettled()`, `Promise.any()`, `Promise.race()`, `Promise.withResolvers()` |

### Promise States
Sebuah `Promise` selalu berada dalam salah satu dari tiga status berikut:
| Status | Deskripsi |
| :--- | :--- |
| Pending | Operasi asinkron belum selesai dikerjakan. |
| Fulfilled | Operasi telah selesai dengan hasil berhasil. |
| Rejected | Operasi mengalami kegagalan. |
* Sebuah `Promise` disebut settled (selesai/tetap) ketika statusnya sudah berubah menjadi fulfilled atau rejected.
* Sebuah `Promise` hanya dapat berstatus settled satu kali saja.

## Attribute
Berikut adalah daftar konstruktor, metode instance, dan metode statis pada objek `Promise` beserta parameter dan nilai kembaliannya.
### Status Promise
Konstruktor `new Promise(executor)` digunakan untuk membuat objek `Promise` baru.
* Parameter: `executor` sebuah fungsi yang menerima dua fungsi lain sebagai argumen, yaitu `resolve` dan `reject`.
* Nilai kembalian (Return Value): Objek `Promise` baru.

### Metode Instance 
| Metode | Sintaks | Parameter | Nilai Kembalian | Deskripsi |
| :--- | :--- | :--- | :--- | :--- |
| `then()` | `promise.then(onFulfilled, onRejected)` | `onFulfilled` (opsional): fungsi saat fulfilled. `onRejected` (opsional): fungsi saat rejected. | Sebuah `Promise` baru | Mendaftarkan fungsi handler untuk menangani hasil Promise. Dipanggil secara langsung dan dieksekusi secara asinkron setelah Promise awal berstatus settled. |
| `catch()` | `promise.catch(onRejected)` | `onRejected`: fungsi yang dipanggil dengan alasan penolakan (rejection reason). | Sebuah `Promise` baru | Mendaftarkan fungsi untuk menangani Promise yang ditolak (rejected). Bekerja seperti `then(undefined, onRejected)`. |
| `finally()` | `promise.finally(onFinally)` | `onFinally`: fungsi yang dipanggil tanpa argumen saat Promise berstatus settled. | Sebuah `Promise` baru | Mendaftarkan fungsi yang tetap dijalankan baik ketika Promise berstatus fulfilled maupun rejected. |

### Metode Statistik
| Metode | Sintaks | Nilai Kembalian | Deskripsi & Kondisi Settled |
| :--- | :--- | :--- | :--- |
| `Promise.resolve()` | `Promise.resolve(value)` | Sebuah `Promise` yang resolved dengan nilai tersebut. | Membuat atau mengembalikan Promise yang langsung terpenuhi dengan satu nilai. |
| `Promise.reject()` | `Promise.reject(reason)` | Sebuah `Promise` yang rejected. | Membuat Promise yang langsung ditolak dengan suatu alasan kesalahan. |
| `Promise.all()` | `Promise.all(iterable)` | `Promise` berisi array nilai jika semua terpenuhi. | Menunggu seluruh *Promise* input terpenuhi (fulfilled), atau langsung menolak (reject) jika salah satu Promise input gagal. |
| `Promise.allSettled()` | `Promise.allSettled(iterable)` | `Promise` berisi array objek hasil (properti `status` dan `value`/`reason`). | Menunggu seluruh Promise input mencapai status settled, baik yang berhasil maupun yang gagal. |
| `Promise.any()` | `Promise.any(iterable)` | `Promise` dengan nilai Promise pertama yang terpenuhi (atau `AggregateError` jika semua gagal). | Terpenuhi ketika ada satu Promise input pertama yang berhasil. Promise yang gagal akan diabaikan kecuali semuanya gagal. |
| `Promise.race()` | `Promise.race(iterable)` | `Promise` dengan nilai atau alasan dari Promise tercepat. | Menjadi settled segera setelah Promise input pertama selesai, baik berhasil maupun gagal. |
| `Promise.try()` | `Promise.try(func)` | Sebuah `Promise` hasil eksekusi fungsi. | Menjalankan sebuah fungsi dan membungkus hasilnya ke dalam sebuah `Promise`. |
| `Promise.withResolvers()` | `Promise.withResolvers()` | Objek berisi 3 properti: `promise`, `resolve`, dan `reject`. | Membuat objek `Promise` baru sekaligus mengekspos fungsi `resolve` dan `reject` ke luar konstruktor. |

## Example
### Contoh 1
```javascript
const cekStok = new Promise(function (resolve, reject) {
  const stokTersedia = true;

  if (stokTersedia) {
    resolve("Barang tersedia di gudang");
  } else {
    reject("Stok barang habis");
  }
});

cekStok
  .then(function (pesan) {
    console.log(pesan);
  })
  .catch(function (error) {
    console.log("Error:", error);
  })
  .finally(function () {
    console.log("Pengecekan stok selesai.");
  });
```

### Contoh 2
```javascript
const nama = Promise.resolve("Budi");
const kota = Promise.resolve("Tangerang");

Promise.all([nama, kota]).then(function (hasil) {
  console.log("Data lengkap:", hasil);
});
```

### Contoh 3
```javascript
const tugas1 = Promise.resolve("Unggah foto berhasil");
const tugas2 = Promise.reject("Unggah video gagal");

Promise.allSettled([tugas1, tugas2]).then(function (laporan) {
  console.log(laporan);
});
```

### Contoh 4
```javascript
const serverA = new Promise(function (resolve) {
  setTimeout(function () {
    resolve("Respons dari Server A");
  }, 800);
});

const serverB = new Promise(function (resolve) {
  setTimeout(function () {
    resolve("Respons dari Server B");
  }, 300);
});

Promise.race([serverA, serverB]).then(function (tercepat) {
  console.log(tercepat);
});
```

### Contoh 5
```javascript
const { promise, resolve, reject } = Promise.withResolvers();

setTimeout(function () {
  resolve("Proses unduhan selesai");
}, 500);

promise
  .then(function (status) {
    console.log(status);
  })
  .catch(function (err) {
    console.log(err);
  });
```
## Security and Privacy
JavaScript Promise merupakan mekanisme untuk mengelola operasi asinkron. Promise tidak secara langsung menyediakan fitur keamanan atau perlindungan privasi, tetapi penggunaannya tetap perlu memperhatikan beberapa hal berikut:
1. Penanganan Kesalahan  
   Gunakan `catch()` untuk menangani kesalahan atau penolakan Promise agar kegagalan operasi dapat ditangani dengan baik.
2. Perlindungan Informasi Sensitif  
   Hindari menampilkan atau menyimpan informasi sensitif, seperti password dan token autentikasi, melalui pesan kesalahan atau log yang dapat diakses pihak lain.
3. Validasi Data  
   Pastikan data yang diterima dari operasi asinkron divalidasi sebelum digunakan oleh aplikasi.
4. Penanganan Kegagalan Operasi  
   Gunakan `Promise.allSettled()` jika seluruh hasil operasi perlu diperiksa, termasuk operasi yang berhasil maupun gagal.
5. Pengelolaan Proses Asinkron  
   Perhatikan kemungkinan terjadinya kegagalan jaringan atau keterlambatan respons ketika Promise menjalankan operasi yang melibatkan server atau layanan eksternal.

## Technical Summary
Perbandingan ringkas antar metode pada objek `Promise` berdasarkan nilai kembalian dan hal yang ditangani :

| Metode | Nilai Kembalian | Menangani  |
| :--- | :--- | :--- |
| `then()` | Sebuah `Promise` baru | Keberhasilan  atau kegagalan  |
| `catch()` | Sebuah `Promise` baru | Kegagalan |
| `finally()` | Sebuah `Promise` baru | Status selesai |
| `Promise.resolve()` | `Promise` yang terpenuhi | Satu nilai |
| `Promise.reject()` | `Promise` yang ditolak | Satu alasan kegagalan |
| `Promise.all()` | Sebuah `Promise` | Semua nilai yang terpenuhi |
| `Promise.allSettled()` | Sebuah `Promise` | Semua hasil yang selesai  |
| `Promise.any()` | Sebuah `Promise` | Pemenuhan pertama  |
| `Promise.race()` | Sebuah `Promise` | Penyelesaian pertama  |
| `Promise.withResolvers()` | Sebuah objek | Fungsi resolve/reject eksternal |

## Specifications
| Komponen | Keterangan |
|---|---|
| Bahasa Pemrograman | JavaScript |
| Konsep Utama | Promise dan Asynchronous Programming |
| Objek Utama | `Promise` |
| Konstruktor | `new Promise()` |
| Parameter Konstruktor | `executor`, `resolve`, dan `reject` |
| Status Promise | `pending`, `fulfilled`, dan `rejected` |
| Status Akhir | `settled` |
| Metode Instance | `then()`, `catch()`, dan `finally()` |
| Metode Statis | `Promise.resolve()`, `Promise.reject()`, `Promise.all()`, `Promise.allSettled()`, `Promise.any()`, `Promise.race()`, `Promise.try()`, dan `Promise.withResolvers()` |
| Fungsi `resolve` | Menandai Promise sebagai berhasil atau fulfilled. |
| Fungsi `reject` | Menandai Promise sebagai gagal atau rejected. |
| Fungsi `then()` | Menangani hasil Promise yang berhasil atau gagal. |
| Fungsi `catch()` | Menangani Promise yang ditolak. |
| Fungsi `finally()` | Menjalankan fungsi setelah Promise mencapai status settled. |
| Tujuan Penggunaan | Mengelola hasil operasi asinkron dan menangani keberhasilan maupun kegagalan proses. |

## Compability
Pada materi W3Schools disebutkan dukungan browser (*Browser Support*) untuk fitur `Promise.allSettled()` yang merupakan bagian dari **ES2020** (didukung penuh oleh seluruh browser modern sejak September 2020):
| Browser | Versi Minimum | Tanggal Rilis |
| :--- | :--- | :--- |
| Chrome | 85 | Agustus 2020 |
| Edge | 85 | Agustus 2020 |
| Firefox | 79 | Maret 2020 |
| Safari | 14 | September 2020 |
| Opera | 71 | September 2020 |

## Reference
W3Schools. (n.d.). *JavaScript Promise Object Reference*. https://www.w3schools.com/js/js_promise_reference.asp
