---
date: 2026-12-29T09:00:00+07:00
title: "JavaScript Async Study Path"
group: "JavaScript"
sorts: 233
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi pemrograman asinkron pada JavaScript"
---

## General

*Asynchronous* (asinkron) adalah cara menjalankan tugas yang butuh waktu tanpa menghentikan baris kode lainnya. Selagi menunggu hasil, program tetap bisa mengerjakan hal lain sehingga halaman tidak terasa macet.

## Attribute

| Atribut | Penjelasan |
|---|---|
| *Callback* | Fungsi yang diserahkan ke fungsi lain untuk dipanggil nanti |
| `Promise` | Objek penampung hasil yang belum tentu langsung tersedia |
| `async` | Menandai fungsi yang selalu mengembalikan `Promise` |
| `await` | Menunggu `Promise` selesai di dalam fungsi atau modul |
| `Promise.all()` | Menunggu beberapa `Promise` sekaligus |
| *Event loop* | Pengatur giliran eksekusi kode |

## Example

### code snipet 1

Menunda tugas dengan *callback*.

```javascript
function sapa(nama, callback) {
  setTimeout(() => callback(`Halo, ${nama}!`), 500);
}

sapa("Budi", (pesan) => console.log(pesan));
console.log("Menunggu sapaan...");
```

Output:

```text
Menunggu sapaan...
Halo, Budi!
```

### code snipet 2

Menangani hasil berhasil dan gagal dengan `Promise`.

```javascript
const cekStok = (jumlah) =>
  new Promise((resolve, reject) => {
    setTimeout(() => {
      if (jumlah > 0) resolve("Stok tersedia");
      else reject("Stok habis");
    }, 500);
  });

cekStok(5).then((hasil) => console.log(hasil));
cekStok(0).catch((error) => console.log(error));
```

Output:

```text
Stok tersedia
Stok habis
```

### code snipet 3

Menulis alur yang lebih mudah dibaca dengan `async` dan `await`.

```javascript
const ambilNama = () =>
  new Promise((resolve) => setTimeout(() => resolve("Sari"), 500));

async function tampilkan() {
  console.log("Memuat...");
  const nama = await ambilNama();
  console.log(`Nama: ${nama}`);
}

tampilkan();
```

Output:

```text
Memuat...
Nama: Sari
```

### code snipet 4

Menjalankan dua tugas secara bersamaan.

```javascript
const tugas = (nama, ms) =>
  new Promise((resolve) => setTimeout(() => resolve(nama), ms));

async function main() {
  const mulai = Date.now();
  const hasil = await Promise.all([tugas("Teh", 1000), tugas("Roti", 1000)]);
  const detik = Math.round((Date.now() - mulai) / 1000);
  console.log(hasil);
  console.log(`Selesai dalam sekitar ${detik} detik`);
}

main();
```

Output:

```text
[ 'Teh', 'Roti' ]
Selesai dalam sekitar 1 detik
```

### code snipet 5

Urutan eksekusi pada *event loop*.

```javascript
console.log("A: sinkron");
setTimeout(() => console.log("D: timer"), 0);
Promise.resolve().then(() => console.log("C: promise"));
console.log("B: sinkron");
```

Output:

```text
A: sinkron
B: sinkron
C: promise
D: timer
```

## Security and Privacy

- Hindari menaruh kata sandi atau *API key* pada kode yang berjalan di *browser*.
- Kirim dan terima data melalui HTTPS.
- Tangani kegagalan dengan `catch` atau `try...catch`, tanpa menampilkan rincian sensitif kepada pengguna.

## Technical Summary

- Kode sinkron dijalankan lebih dulu, disusul antrean `Promise`, lalu *timer*.
- `async` dan `await` tetap bekerja di atas `Promise`.
- Tugas yang tidak saling bergantung bisa dijalankan bersamaan untuk menghemat waktu.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript |
| `Promise` | Diperkenalkan pada ES2015 (ES6) |
| `async` dan `await` | Diperkenalkan pada ES2017 |
| Ekstensi file | `.js` |

## Compability

| Teknologi | Keterangan |
|---|---|
| Browser modern | Mendukung `Promise`, `async`, dan `await` |
| Node.js | Mendukung `async` dan `await` sejak versi 7.6 |
| Python | Memiliki `async` dan `await` dengan pustaka seperti `asyncio` |
| C# | Memiliki `async` dan `await` dengan tipe `Task` |

## Reference

- W3Schools. (n.d.). *JavaScript asynchronous study path*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_asynchronous.asp
