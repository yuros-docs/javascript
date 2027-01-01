---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Async Debugging"
group: "JavaScript"
sorts: 225
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi cara melacak kesalahan pada kode asinkron JavaScript"
---

## General

*Async debugging* adalah proses mencari di bagian mana kode asinkron berhenti dan apa penyebabnya. Proses ini lebih rumit daripada kode biasa karena hasil datang belakangan dan beberapa operasi bisa berjalan bersamaan.

## Attribute

| Atribut | Penjelasan |
|---|---|
| `console.log()` | Mencatat urutan kejadian |
| `try...catch` | Menangkap `Promise` yang ditolak |
| `response.ok` | Memeriksa apakah status HTTP berhasil |
| `finally` | Menjalankan langkah penutup, baik berhasil maupun gagal |
| `debugger` / *breakpoint* | Menjeda program untuk memeriksa variabel |
| Tab *Network* | Memantau permintaan, status, dan waktu unduh |

## Example

### code snipet 1

Melacak urutan eksekusi dengan log.

```javascript
console.log("Sebelum");
const janji = new Promise((resolve) => setTimeout(() => resolve("Data"), 500));
console.log("Sesudah:", janji);
janji.then((hasil) => console.log("Hasil:", hasil));
```

Output:

```text
Sebelum
Sesudah: Promise { <pending> }
Hasil: Data
```

### code snipet 2

Menangkap kesalahan dengan `try...catch`.

```javascript
async function bacaData(teks) {
  try {
    const data = JSON.parse(await Promise.resolve(teks));
    console.log(data.judul);
  } catch (error) {
    console.log("Gagal:", error.name);
  }
}

bacaData("{judul: Kamus}");
```

Output:

```text
Gagal: SyntaxError
```

### code snipet 3

Memeriksa `response.ok`, karena `fetch()` tidak otomatis gagal saat status 404.

```javascript
// Response buatan untuk meniru server, tanpa jaringan
async function muat() {
  const response = new Response(null, { status: 404 });

  if (!response.ok) {
    console.log("HTTP Error:", response.status);
    return;
  }
  console.log(await response.text());
}

muat();
```

Output:

```text
HTTP Error: 404
```

### code snipet 4

Menemukan `await` yang terlupa.

```javascript
const ambilJudul = () => Promise.resolve("Ensiklopedia");

async function main() {
  const salah = ambilJudul();
  console.log(salah);

  const benar = await ambilJudul();
  console.log(benar);
}

main();
```

Output:

```text
Promise { 'Ensiklopedia' }
Ensiklopedia
```

### code snipet 5

Menutup proses dengan `finally`.

```javascript
async function cariBuku() {
  console.log("Mulai mencari...");
  try {
    await Promise.reject(new Error("Buku tidak ditemukan"));
  } catch (error) {
    console.log(error.message);
  } finally {
    console.log("Pencarian selesai");
  }
}

cariBuku();
```

Output:

```text
Mulai mencari...
Buku tidak ditemukan
Pencarian selesai
```

## Security and Privacy

- Hapus log yang memuat kata sandi, *token*, atau data pribadi sebelum aplikasi dipublikasikan.
- Tampilkan pesan error yang umum kepada pengguna dan simpan rincian teknis untuk pengembang.
- Jangan meninggalkan pernyataan `debugger` pada kode produksi.
- Tutupi data sensitif saat membagikan tangkapan layar tab *Network*.

## Technical Summary

- Cari dulu lokasi berhentinya kode, lalu penyebabnya.
- `Promise` yang ditolak ditangani dengan `catch`, sedangkan status HTTP diperiksa lewat `response.ok`.
- Pastikan `await` tidak terlupa.
- Gunakan *breakpoint* pada baris `await` dan periksa tab *Network*.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript |
| `async` dan `await` | Diperkenalkan pada ES2017 |
| `Promise.prototype.finally()` | Diperkenalkan pada ES2018 |
| `fetch()` dan `Response` | Bagian dari Fetch API |

## Compability

| Teknologi | Keterangan |
|---|---|
| Chrome, Edge, Firefox, Safari modern | Menyediakan *Developer Tools* dengan *Console*, *breakpoint*, dan tab *Network* |
| Node.js | Mendukung `fetch()` dan `Response` secara bawaan sejak versi 18 |
| VS Code | Menyediakan *debugger* untuk JavaScript |

## Reference

- W3Schools. (n.d.). *Debugging asynchronous JavaScript*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_async_debug.asp
