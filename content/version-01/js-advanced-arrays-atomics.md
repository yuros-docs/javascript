---
date: 2026-12-28T12:46:00+07:00
title: "JavaScript Advanced Atomics"
group: "JavaScript"
sorts: 310
terms: "programing"
owner: "Kaesya Nursyafitri "
description: "Explanation of Atomics in shared memory, including code examples and output."
---
## General
`Atomics` adalah objek global (seperti `Math`) berisi method statis untuk operasi pada shared memory. Fitur ini dipakai untuk berbagi data antar worker.

**Mengapa perlu Atomics:** jika beberapa thread mengakses data yang sama, dapat terjadi race condition. Operasi atomic tidak bisa disela di tengah jalan.

**Kebutuhan:** `SharedArrayBuffer`, typed array seperti `Int32Array`, dan satu atau lebih worker yang berbagi buffer.
## Attribute
| Method | Keterangan |
|---|---|
| `load()` | Membaca nilai |
| `store()` | Menyimpan nilai dan mengembalikannya |
| `add()` | Menambah, mengembalikan nilai lama |
| `sub()` | Mengurangi, mengembalikan nilai lama |
| `and()` | Bitwise AND, mengembalikan nilai lama |
| `or()` | Bitwise OR, mengembalikan nilai lama |
| `xor()` | Bitwise XOR, mengembalikan nilai lama |
| `exchange()` | Mengganti nilai, mengembalikan nilai lama |
| `compareExchange()` | Mengganti hanya jika nilai sesuai harapan, mengembalikan nilai lama |
| `wait()` | Menahan thread sampai nilai berubah atau waktu habis (khusus worker di browser) |
| `notify()` | Membangunkan thread yang menunggu |
## Example
Contoh dijalankan dengan Node.js v22.
###  code snipet 1
**Basic Atomics Usage**
Membuat shared buffer dan `Int32Array`, lalu mengisi empat elemen.
```js
const sab = new SharedArrayBuffer(16); // 4 elemen Int32
const data = new Int32Array(sab);
Atomics.store(data, 0, 10);
Atomics.store(data, 1, 20);
Atomics.store(data, 2, 30);
Atomics.store(data, 3, 40);
console.log(data.join(", "));
```
**Output:**
```text
10, 20, 30, 40
```
###  code snipet 2
**Atomic Read and Write**
`store()` menulis dan mengembalikan nilai yang disimpan. `load()` membaca nilai saat ini.
```js
const sab = new SharedArrayBuffer(16); // 4 elemen Int32
const data = new Int32Array(sab);
console.log(Atomics.store(data, 0, 100));
console.log(Atomics.load(data, 0));
```
**Output:**

```text
100
100
```
###  code snipet 3
**Atomic Add and Subtract**
`add()` dan `sub()` mengubah nilai, tetapi mengembalikan nilai **lama**.
```js
const sab = new SharedArrayBuffer(16); // 4 elemen Int32
const data = new Int32Array(sab);
Atomics.store(data, 0, 5);
console.log("lama:", Atomics.add(data, 0, 3));
console.log("baru:", Atomics.load(data, 0));

Atomics.store(data, 1, 10);
console.log("lama:", Atomics.sub(data, 1, 4));
console.log("baru:", Atomics.load(data, 1));
```
**Output:**
```text
lama: 5
baru: 8
lama: 10
baru: 6
```
###  code snipet 4
**Exchange and CompareExchange**
`exchange()` selalu mengganti nilai. `compareExchange()` hanya mengganti jika nilai saat ini sama dengan yang diharapkan.
```js
const sab = new SharedArrayBuffer(16); // 4 elemen Int32
const data = new Int32Array(sab);
Atomics.store(data, 0, 1);
console.log("exchange, lama:", Atomics.exchange(data, 0, 10));

Atomics.compareExchange(data, 0, 10, 20); // cocok
console.log("sekarang:", Atomics.load(data, 0));

Atomics.compareExchange(data, 0, 10, 99); // tidak cocok
console.log("sekarang:", Atomics.load(data, 0));
```
**Output:**
```text
exchange, lama: 1
sekarang: 20
sekarang: 20
```
###  code snipet 5
**wait() and notify()**
`wait()` menidurkan thread, `notify()` membangunkannya. Di browser, `wait()` hanya boleh di worker.
```js
const { Worker, isMainThread, workerData } = require("node:worker_threads");

if (isMainThread) {
  const data = new Int32Array(new SharedArrayBuffer(4));
  new Worker(__filename, { workerData: data });

  setTimeout(() => {
    Atomics.store(data, 0, 1);
    Atomics.notify(data, 0, 1);
  }, 1000);
} else {
  const data = workerData;
  console.log("Worker menunggu...");
  Atomics.wait(data, 0, 0); // tidur selama nilainya 0
  console.log("Worker bangun, nilai:", Atomics.load(data, 0));
}
```
**Output:**
```text
Worker menunggu...
Worker bangun, nilai: 1
```
## Security and Privacy
Browser dapat mensyaratkan header khusus (COOP/COEP) sebelum `SharedArrayBuffer` bisa dipakai. Privasi tidak dibahas.
## Technical Summary
- Atomics dipakai untuk komunikasi antar thread lewat shared memory.
- Digunakan bersama `SharedArrayBuffer` dan typed array.
- Gunakan hanya jika butuh sinkronisasi tingkat rendah. Sebagian besar kode JavaScript tidak memerlukannya.
## Spesifications
| Item | Keterangan |
|---|---|
| Teknologi | Objek global `Atomics` |
| Dipakai bersama | `SharedArrayBuffer`, typed array, Web Worker atau Worker Threads |
| Dokumen spesifikasi | Tidak dibahas di sumber |
## Compability
| Teknologi | Informasi |
|---|---|
| Browser | `wait()` hanya di worker; `SharedArrayBuffer` dapat memerlukan COOP/COEP |
| Node.js | Contoh diuji dengan Worker Threads |
## Reference
- W3Schools. (n.d.). *JavaScript atomics*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_atomics.asp
