---
date: 2026-12-29T10:00:00+07:00
title: "JavaScript Asynchronous AbortController"
group: ""
sorts: 1
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Dokumentasi tentang penggunaan AbortController untuk membatalkan operasi asynchronous dalam JavaScript."
---

## General

`AbortController` adalah objek bawaan JavaScript yang digunakan untuk menghentikan operasi asynchronous yang sedang berjalan. Fitur ini sering diterapkan pada permintaan jaringan menggunakan `fetch()`.

Pembatalan berguna ketika suatu proses sudah tidak dibutuhkan, misalnya ketika pengguna menekan tombol batal, mengganti kata pencarian, meninggalkan halaman, atau ketika permintaan membutuhkan waktu terlalu lama. Dengan menghentikan proses yang tidak diperlukan, aplikasi dapat menggunakan sumber daya dengan lebih efisien dan memberikan respons yang lebih baik.

Untuk menggunakannya, buat objek `AbortController` dengan `new AbortController()`. Objek tersebut menyediakan `signal` yang diberikan kepada operasi asynchronous. Ketika `abort()` dipanggil, operasi yang menggunakan sinyal tersebut akan dibatalkan.

## Attribute

| Komponen | Penjelasan |
|---|---|
| `AbortController` | Objek JavaScript untuk mengendalikan pembatalan operasi asynchronous. |
| `new AbortController()` | Membuat objek AbortController baru. |
| `controller.signal` | Sinyal yang diteruskan ke operasi yang dapat dibatalkan. |
| `signal` | Opsi pada `fetch()` yang menghubungkan permintaan dengan AbortController. |
| `controller.abort()` | Memicu pembatalan operasi yang menggunakan sinyal controller tersebut. |
| `AbortError` | Nama error yang umumnya muncul ketika operasi dibatalkan melalui AbortController. |
| Controller baru | Setiap permintaan baru sebaiknya menggunakan controller baru karena controller yang sudah dibatalkan tidak dapat digunakan kembali. |

## Example

Contoh berikut menggunakan skenario yang berbeda dari contoh pada sumber. Contoh permintaan jaringan memerlukan alamat URL yang dapat diakses dan lingkungan browser.

### code snipet 1

Membuat AbortController dan memeriksa status sinyalnya.

```javascript
const controller = new AbortController();

console.log(controller.signal.aborted); // false

controller.abort();

console.log(controller.signal.aborted); // true
```

### code snipet 2

Membatalkan permintaan untuk mengambil data daftar produk.

```javascript
const controller = new AbortController();

fetch("https://jsonplaceholder.typicode.com/posts", {
  signal: controller.signal
})
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => {
    if (error.name === "AbortError") {
      console.log("Permintaan produk dibatalkan");
    } else {
      console.log("Terjadi kesalahan:", error);
    }
  });

// Batalkan permintaan
controller.abort();
```

### code snipet 3

Menggunakan tombol untuk memulai dan membatalkan pengambilan data.

```html
<button id="start">Ambil Data</button>
<button id="cancel">Batalkan</button>
<p id="status"></p>

<script>
let controller;

document.getElementById("start").onclick = async function () {
  controller = new AbortController();
  document.getElementById("status").textContent = "Memuat data...";

  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users",
      { signal: controller.signal }
    );
    const data = await response.json();
    document.getElementById("status").textContent =
      "Jumlah pengguna: " + data.length;
  } catch (error) {
    document.getElementById("status").textContent =
      error.name === "AbortError" ? "Proses dibatalkan" : "Terjadi kesalahan";
  }
};

document.getElementById("cancel").onclick = function () {
  if (controller) controller.abort();
};
</script>
```

### code snipet 4

Membatalkan permintaan sebelumnya ketika pengguna melakukan pencarian baru.

```javascript
let searchController;

async function cariBuku(kataKunci) {
  if (searchController) {
    searchController.abort();
  }

  searchController = new AbortController();

  try {
    const response = await fetch(
      "https://example.com/search?query=" + encodeURIComponent(kataKunci),
      { signal: searchController.signal }
    );

    const hasil = await response.json();
    console.log(hasil);
  } catch (error) {
    if (error.name !== "AbortError") {
      console.log("Pencarian gagal:", error);
    }
  }
}

cariBuku("pemrograman");
cariBuku("javascript");
```

### code snipet 5

Membuat controller baru untuk setiap proses pengambilan informasi cuaca.

```javascript
async function ambilCuaca() {
  const controller = new AbortController();

  const timer = setTimeout(() => {
    controller.abort();
  }, 3000);

  try {
    const response = await fetch(
      "https://example.com/weather",
      { signal: controller.signal }
    );

    const data = await response.json();
    console.log(data);
  } catch (error) {
    if (error.name === "AbortError") {
      console.log("Permintaan dihentikan karena melewati batas waktu");
    } else {
      console.log("Gagal mengambil data:", error);
    }
  } finally {
    clearTimeout(timer);
  }
}

ambilCuaca();
```

## Security and Privacy

`AbortController` membantu mengelola permintaan yang tidak lagi diperlukan, tetapi bukan alat keamanan atau perlindungan data. Membatalkan permintaan tidak menjamin bahwa server belum menerima atau memproses permintaan tersebut.

Beberapa hal yang perlu diperhatikan:

- Jangan menganggap pembatalan sebagai pengganti autentikasi, otorisasi, atau validasi data di server.
- Hindari memasukkan kata sandi, token, atau informasi pribadi ke dalam log ketika menangani error.
- Tangani `AbortError` secara terpisah agar pembatalan yang disengaja tidak dianggap sebagai kegagalan aplikasi.
- Validasi data yang diterima dari server sebelum digunakan.
- Jika operasi sudah mencapai server, pembatalan di sisi browser tidak otomatis membatalkan pekerjaan yang sedang dilakukan server.

## Technical Summary

`AbortController` menghubungkan objek pengendali dengan operasi asynchronous melalui `AbortSignal`. Pada `fetch()`, sinyal diberikan melalui properti `signal` dalam objek opsi.

Alur penggunaannya:

1. Buat controller menggunakan `new AbortController()`.
2. Ambil sinyal melalui `controller.signal`.
3. Sertakan sinyal tersebut pada opsi operasi, misalnya `fetch()`.
4. Panggil `controller.abort()` ketika operasi perlu dihentikan.
5. Tangani penolakan Promise, khususnya error dengan nama `AbortError`.
6. Buat controller baru untuk permintaan berikutnya setelah controller sebelumnya dibatalkan.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Teknologi | JavaScript |
| Fitur | AbortController dan AbortSignal |
| Kategori | Asynchronous JavaScript / Web API |
| Tujuan | Membatalkan operasi asynchronous yang mendukung AbortSignal |
| Penggunaan umum | Membatalkan permintaan `fetch()` |
| Pembuatan objek | `new AbortController()` |
| Sinyal pembatalan | `controller.signal` |
| Metode pembatalan | `controller.abort()` |
| Penanganan hasil | Promise dengan `try...catch` atau `.catch()` |

## Compability

| Teknologi / Lingkungan | Kompatibilitas dan keterangan |
|---|---|
| Browser modern | Mendukung AbortController dan penggunaannya bersama Fetch API. |
| Fetch API | Dapat menerima `AbortSignal` melalui opsi `signal`. |
| JavaScript ES Modules | Dapat digunakan seperti JavaScript pada umumnya selama lingkungan menyediakan API terkait. |
| Web Workers | Tersedia pada lingkungan worker yang mendukung AbortController. |
| Node.js | Mendukung AbortController pada versi modern; dukungan API yang digunakan tetap bergantung pada versi Node.js. |
| Browser lama | Mungkin memerlukan pemeriksaan dukungan atau pendekatan alternatif. |

## Reference

- https://www.w3schools.com/js/js_async_abortcontroller.asp
