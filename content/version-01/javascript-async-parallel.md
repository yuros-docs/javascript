---
date: 2026-12-29T00:09:00+07:00
title: "Async Parallel"
group: "JavaScript"
sorts: 229
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Explanation of running multiple asynchronous operations concurrently in JavaScript using Promise combinators such as Promise.all, Promise.allSettled, Promise.race, and Promise.any."
---

## General

Dalam JavaScript, menjalankan beberapa proses asinkron (seperti permintaan API atau pengambilan data) secara berurutan menggunakan `await` satu per satu dapat memperlambat waktu eksekusi total. Untuk meningkatkan efisiensi, proses yang tidak saling bergantung sebaiknya dijalankan secara paralel (bersamaan).

JavaScript menyediakan beberapa metode kombinator *Promise* untuk menangani eksekusi paralel:
* **`Promise.all()`**: Menjalankan seluruh *Promise* secara bersamaan dan mengembalikan satu *array* hasil jika semuanya berhasil. Jika salah satu gagal (*rejected*), seluruh proses langsung dianggap gagal.
* **`Promise.allSettled()`**: Menunggu seluruh *Promise* selesai baik berhasil maupun gagal, lalu mengembalikan array status masing-masing *Promise*.
* **`Promise.race()`**: Mengembalikan hasil dari *Promise* yang paling cepat selesai, baik berhasil maupun gagal.
* **`Promise.any()`**: Mengembalikan hasil dari *Promise* pertama yang berhasil (*fulfilled*), dan mengabaikan yang gagal kecuali semuanya gagal.

## Attribute

* **`Promise.all(iterable)`**: *Fail-fast*; langsung *reject* jika ada satu *Promise* yang gagal.
* **`Promise.allSettled(iterable)`**: Selalu *fulfilled* setelah semua *Promise* selesai dengan properti `status` (`fulfilled`/`rejected`).
* **`Promise.race(iterable)`**: Mengambil hasil dari proses tercepat.
* **`Promise.any(iterable)`**: Mengambil hasil pertama yang berhasil.

## Example

### code snipet 1

Mengambil data profil pengguna dan daftar transaksi secara bersamaan menggunakan `Promise.all()`.

```javascript
async function loadDashboard() {
  const getProfile = Promise.resolve({ name: "Haikal", role: "Mahasiswa" });
  const getOrders = Promise.resolve(["Buku", "Laptop"]);

  const [profile, orders] = await Promise.all([getProfile, getOrders]);
  console.log("Profil:", profile.name);
  console.log("Jumlah Pesanan:", orders.length);
}

loadDashboard();
```

**Output:**

```text
Profil: Haikal
Jumlah Pesanan: 2
```

### code snipet 2

Menangani beberapa tugas secara paralel di mana salah satu tugas gagal menggunakan `Promise.allSettled()`.

```javascript
async function checkServices() {
  const serviceA = Promise.resolve("Service A OK");
  const serviceB = Promise.reject("Service B Down");

  const results = await Promise.allSettled([serviceA, serviceB]);
  results.forEach((res) => console.log(res.status, res.value || res.reason));
}

checkServices();
```

**Output:**

```text
fulfilled Service A OK
rejected Service B Down
```

### code snipet 3

Mengambil respons tercepat antara dua simulasi server menggunakan `Promise.race()`.

```javascript
const serverJakarta = new Promise((resolve) =>
  setTimeout(() => resolve("Respons dari Jakarta"), 300)
);
const serverSingapore = new Promise((resolve) =>
  setTimeout(() => resolve("Respons dari Singapore"), 150)
);

Promise.race([serverJakarta, serverSingapore]).then((fastest) => {
  console.log(fastest);
});
```

**Output:**

```text
Respons dari Singapore
```

### code snipet 4

Mengambil data pertama yang berhasil dari beberapa sumber cadangan menggunakan `Promise.any()`.

```javascript
const mirror1 = Promise.reject("Mirror 1 tidak tersedia");
const mirror2 = Promise.resolve("Data berhasil dari Mirror 2");
const mirror3 = Promise.resolve("Data berhasil dari Mirror 3");

Promise.any([mirror1, mirror2, mirror3]).then((result) => {
  console.log(result);
});
```

**Output:**

```text
Data berhasil dari Mirror 2
```

### code snipet 5

Memproses beberapa nilai secara paralel dengan kombinasi `Array.map()` dan `Promise.all()`.

```javascript
function hitungKuadratAsync(angka) {
  return new Promise((resolve) => {
    setTimeout(() => resolve(angka * angka), 100);
  });
}

async function prosesDaftar() {
  const numbers = [2, 4, 6];
  const results = await Promise.all(numbers.map(hitungKuadratAsync));
  console.log("Hasil:", results);
}

prosesDaftar();
```

**Output:**

```text
Hasil: [4, 16, 36]
```

## Security and Privacy

Pastikan penanganan *error* (`try...catch`) diterapkan pada eksekusi paralel agar kegagalan salah satu permintaan tidak membocorkan detail sistem atau menghentikan proses penting tanpa kontrol.

## Technical Summary

Kombinator *Promise* memanfaatkan *event loop* JavaScript untuk memulai beberapa operasi I/O asinkron tanpa memblokir *main thread*, lalu mengumpulkan hasilnya setelah seluruh atau sebagian *Promise* menyelesaikan statusnya.

## Spesifications

* `Promise.all()` dan `Promise.race()`: ECMAScript 2015 (ES6).
* `Promise.allSettled()`: ECMAScript 2020 (ES2020).
* `Promise.any()`: ECMAScript 2021 (ES2021).

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| Modern Web Browsers & Node.js | Kompatibel | Didukung penuh pada browser modern dan Node.js versi terbaru. |

## Reference

* W3Schools. (n.d.). *JS Async Parallel*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/js/js_async_parallel.asp
