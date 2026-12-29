---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Async Programming"
group: "JavaScript"
sorts: 230
terms: "programing"
owner: "Nur Adelia Sispa"
description: "Explanation of asynchronous programming in JavaScript along with sample code."
---

## General

Asynchronous programming adalah cara agar program tidak berhenti menunggu tugas yang lama, seperti mengambil data dari server atau menjalankan timer. Sambil menunggu, JavaScript bisa mengerjakan kode lain, lalu memproses hasilnya setelah tugas tersebut selesai.

Hasil dari proses asynchronous bisa ditangani dengan callback, Promise, atau `async`/`await`.

## Attribute

| Istilah | Penjelasan |
|---|---|
| `setTimeout()` | Menjalankan fungsi setelah waktu tertentu |
| Callback | Fungsi yang dikirim ke fungsi lain |
| Promise | Objek untuk hasil yang tersedia nanti |
| `then()` | Menangani hasil yang berhasil |
| `catch()` | Menangani kegagalan |
| `async` | Membuat fungsi mengembalikan Promise |
| `await` | Menunggu hasil Promise |

## Example

Bentuk umum:

```javascript
async function namaFungsi() {
  const hasil = await prosesAsync();
  console.log(hasil);
}
```

### code snipet 1

Menunggu pesanan makanan.

```javascript
console.log("Pesanan diterima");
setTimeout(() => console.log("Makanan siap"), 2000);
console.log("Menunggu sambil ngobrol");
```

Output:

```
Pesanan diterima
Menunggu sambil ngobrol
Makanan siap
```

### code snipet 2

Mengunduh file dengan callback.

```javascript
function unduh(namaFile, selesai) {
  setTimeout(() => selesai(namaFile + " selesai diunduh"), 1000);
}

unduh("Materi.pdf", (pesan) => console.log(pesan));
```

Output:

```
Materi.pdf selesai diunduh
```

### code snipet 3

Cek stok dengan Promise.

```javascript
const cekStok = new Promise((resolve, reject) => {
  const stok = 0;
  if (stok > 0) {
    resolve("Barang tersedia");
  } else {
    reject("Stok habis");
  }
});

cekStok
  .then((pesan) => console.log(pesan))
  .catch((pesan) => console.log(pesan));
```

Output:

```
Stok habis
```

### code snipet 4

Menyeduh teh dengan async dan await.

```javascript
function tunggu(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

async function seduhTeh() {
  console.log("Menyeduh teh");
  await tunggu(1000);
  console.log("Teh siap");
}

seduhTeh();
```

Output:

```
Menyeduh teh
Teh siap
```

### code snipet 5

Menunggu dua data sekaligus.

```javascript
function ambil(data, ms) {
  return new Promise((resolve) => setTimeout(() => resolve(data), ms));
}

Promise.all([ambil("Nilai", 2000), ambil("Jadwal", 1000)]).then((hasil) => {
  console.log(hasil.join(" dan "));
});
```

Output:

```
Nilai dan Jadwal
```

## Security and Privacy

- Gunakan HTTPS saat mengambil atau mengirim data.
- Jangan menampilkan detail error server kepada pengguna.

## Technical Summary

- JavaScript mengerjakan satu tugas dalam satu waktu, dan event loop mengatur giliran tugas asynchronous.
- `await` dipakai di dalam fungsi `async` atau di module.
- Tangani kegagalan dengan `catch()` atau `try...catch`.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | Promise (ES2015), async/await (ES2017) |
| Ekstensi file | `.js` |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Mendukung Promise dan async/await |
| Node.js | Ya | Dipakai untuk proses server |

## Reference

- W3Schools. (n.d.). *Asynchronous programming*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_async.asp
