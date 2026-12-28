---
date: 2026-12-28T11:30:00+07:00
title: "JavaScript Timers: setTimeout dan setInterval"
group: "JavaScript"
sorts: 178
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "Explanation of JavaScript timers, including code examples and output"
---
## General
Timer adalah fitur untuk menunda eksekusi sebuah fungsi atau menjalankannya berulang pada selang waktu tertentu. Dua method utamanya:

- `setTimeout()` menjalankan fungsi satu kali setelah jeda.
- `setInterval()` menjalankan fungsi berulang kali.

Keduanya menjadwalkan callback untuk dijalankan nanti, dan kode lain tetap berjalan selagi timer menunggu. Callback itu sendiri tidak bersifat asynchronous.
## Attribute
| Method / parameter | Keterangan |
|---|---|
| `setTimeout(fn, delay, ...args)` | Menjalankan `fn` sekali setelah `delay` ms, mengembalikan ID timer |
| `setInterval(fn, delay, ...args)` | Menjalankan `fn` setiap `delay` ms, mengembalikan ID timer |
| `clearTimeout(id)` | Membatalkan timeout |
| `clearInterval(id)` | Menghentikan interval |
| `fn` | Fungsi callback yang dijalankan |
| `delay` | Jeda dalam milidetik |
| `...args` | Argumen tambahan untuk `fn` (opsional) |
## Example
Urutan dan penjelasan mengikuti halaman JavaScript Timers di W3Schools. Kode dibuat sederhana mengikuti kasusnya, dan bagian halaman web disimulasikan di console.
### Run a Function After a Delay
Timer menjalankan fungsi setelah jeda, atau berulang pada selang tertentu. Fungsinya `setTimeout()` dan `setInterval()`, dibatalkan dengan `clearTimeout()` dan `clearInterval()`.
###  code snipet 1
**The setTimeout() Function**
`setTimeout()` menjalankan fungsi satu kali. Jeda dalam milidetik (1000 = 1 detik). Fungsi yang dikirim disebut callback.
```js
function tampilkan() {
  console.log("Pesan muncul setelah 3 detik");
}
setTimeout(tampilkan, 3000);
```
**Output:**
```text
Pesan muncul setelah 3 detik
```
###  code snipet 2
**Passing a Function**
Kirim nama fungsinya saja. Menulis `tampilkan()` membuat fungsi langsung dipanggil dan yang dikirim hanya hasilnya.
```js
function tampilkan() {
  console.log("Halo");
}
setTimeout(tampilkan, 1000); // benar: tanpa ()
console.log("Fungsi dijalankan nanti");
```
**Output:**
```text
Fungsi dijalankan nanti
Halo
```
###  code snipet 3
**Using an Anonymous Function**
Fungsi tanpa nama bisa ditulis langsung di dalam `setTimeout()`.
```js
setTimeout(function () {
  console.log("Halo dari fungsi tanpa nama");
}, 1000);
```
**Output:**
```text
Halo dari fungsi tanpa nama
```
###  code snipet 4
**Timers Do Not Pause JavaScript**
`setTimeout()` langsung selesai didaftarkan dan script berlanjut.
```js
console.log("Mulai");
setTimeout(() => console.log("Timer"), 1000);
console.log("Selesai");
```
**Output:**
```text
Mulai
Selesai
Timer
```
###  code snipet 5
**A Zero Delay**
Jeda 0 tidak berarti langsung jalan. Callback menunggu tugas yang sedang berjalan selesai.
```js
console.log("Mulai");
setTimeout(() => console.log("Timer"), 0);
console.log("Selesai");
```
**Output:**
```text
Mulai
Selesai
Timer
```
###  code snipet 6
**The Delay Is a Minimum**
Jeda adalah waktu paling cepat. Jika JavaScript sibuk, callback ditunda.
```js
setTimeout(() => console.log("Timer"), 100);
for (let i = 0; i < 1e9; i++) {} // loop panjang
console.log("Loop selesai");
```
**Output:**
```text
Loop selesai
Timer
```
###  code snipet 7
**Canceling a Timeout**
ID dari `setTimeout()` diberikan ke `clearTimeout()` untuk membatalkan timer.
```js
const id = setTimeout(() => console.log("Halo"), 3000);
clearTimeout(id); // seperti menekan tombol Stop
console.log("Timer dibatalkan");
```
**Output:**
```text
Timer dibatalkan
```
###  code snipet 8
**The setInterval() Function**
`setInterval()` memanggil fungsi berulang dengan jeda minimal sesuai angka yang diberikan. Contoh menampilkan jam tiap detik.
```js
let n = 0;
const id = setInterval(() => {
  console.log(new Date().toLocaleTimeString("en-GB", { timeZone: "Asia/Jakarta" }));
  if (++n === 3) clearInterval(id); // agar contoh berhenti
}, 1000);
```
**Output:**
```text
11:33:42
11:33:43
11:33:44
```
###  code snipet 9
**Canceling an Interval**
Hentikan dengan `clearInterval()`. Cegah interval kedua dibuat saat yang pertama masih berjalan.
```js
let id = null;
function mulai() {
  if (id !== null) return console.log("Sudah berjalan");
  id = setInterval(() => console.log("Tik"), 500);
}
function berhenti() {
  clearInterval(id);
  id = null;
  console.log("Berhenti");
}
mulai();
mulai();
setTimeout(berhenti, 1200);
```
**Output:**
```text
Sudah berjalan
Tik
Tik
Berhenti
```
### Timeout or Interval?
Pilih sesuai kebutuhan:
| Kebutuhan | Fungsi | Membatalkan |
|---|---|---|
| Sekali | `setTimeout()` | `clearTimeout()` |
| Berulang | `setInterval()` | `clearInterval()` |
###  code snipet 10
**Passing Arguments**
Argumen setelah jeda diteruskan ke callback.
```js
function pesan(salam, nama) {
  console.log(salam + " " + nama);
}
setTimeout(pesan, 2000, "Halo", "John");
```
**Output:**
```text
Halo John
```
###  code snipet 11
**Repeated setTimeout()**
Panggil `setTimeout()` lagi di akhir callback. Jeda berikutnya dihitung setelah callback selesai.
```js
let n = 0;
function ulang() {
  console.log("Proses ke-" + ++n);
  if (n < 3) setTimeout(ulang, 1000);
}
setTimeout(ulang, 1000);
```
**Output:**
```text
Proses ke-1
Proses ke-2
Proses ke-3
```
###  code snipet 12
**A Countdown Example**
Hitung mundur 10 detik. Interval dihentikan saat mencapai nol.
```js
let sisa = 10;
console.log(sisa);
const id = setInterval(() => {
  sisa--;
  if (sisa > 0) return console.log(sisa);
  clearInterval(id);
  console.log("Finished!");
}, 1000);
```
**Output:**
```text
10
9
8
7
6
5
4
3
2
1
Finished!
```
###  code snipet 13
**Avoid Strings as Timer Code**
Jangan kirim string sebagai kode. Kirim fungsi karena lebih aman, jelas, dan mudah di-debug.
```js
// Hindari: setTimeout("console.log('Halo')", 1000);
setTimeout(() => console.log("Halo"), 1000);
```
**Output:**
```text
Halo
```
###  code snipet 14
**Timers Run on the Main Thread**
Browser mengurus waktu tunggu, tetapi callback berjalan di thread utama. Callback yang lama membuat halaman macet.
```js
setTimeout(() => {
  for (let i = 0; i < 1e9; i++) {} // pekerjaan lama
  console.log("Tugas berat selesai");
}, 100);
setTimeout(() => console.log("Tugas ringan harus menunggu"), 200);
```
**Output:**
```text
Tugas berat selesai
Tugas ringan harus menunggu
```
###  code snipet 15
**Common Timer Mistakes**
Lima kesalahan: langsung memanggil fungsi, tidak menyimpan ID, membuat interval ganda, mengharapkan waktu yang tepat, dan lupa menghentikan interval.
```js
let n = 0;
const id = setInterval(() => {   // ID disimpan
  console.log("Jalan");
  if (++n === 2) {
    clearInterval(id);           // jangan lupa dihentikan
    console.log("Dihentikan");
  }
}, 300);
```
**Output:**
```text
Jalan
Jalan
Dihentikan
```
###  code snipet 16
**A Slide Show Example**
Gambar diganti tiap 3 detik dari sebuah array. Operator `%` mengembalikan ke gambar pertama.
```js
const gambar = ["nature.jpg", "snow.jpg", "mountain.jpg"];
let i = 0, n = 0;
const id = setInterval(() => {
  i = (i + 1) % gambar.length;
  console.log(gambar[i]);
  if (++n === 3) clearInterval(id);
}, 3000);
```
**Output:**
```text
snow.jpg
mountain.jpg
nature.jpg
```
### Timers and Asynchronous JavaScript
Timer adalah browser API yang menjadwalkan callback untuk nanti. Callback-nya sendiri tidak asynchronous.
## Security and Privacy
Sumber menyarankan agar tidak memakai string sebagai kode timer. Privasi tidak dibahas.
## Technical Summary
- Jeda ditulis dalam milidetik dan merupakan waktu paling cepat callback dapat berjalan.
- Timer tidak menyela kode yang sedang berjalan.
- Browser menangani proses menunggu, sedangkan callback berjalan di thread utama.
- `setTimeout()` dan `setInterval()` mengembalikan ID untuk membatalkan timer.
## Spesifications
| Item | Keterangan |
|---|---|
| Jenis teknologi | Browser API untuk menjadwalkan callback |
| Bahasa | JavaScript |
| Dokumen spesifikasi | Tidak dibahas di sumber |
## Compability
| Teknologi | Informasi dari sumber |
|---|---|
| Browser | Timer adalah browser API, tetapi versi browser yang didukung tidak dibahas |
| Teknologi lain | Tidak dibahas |
## Reference
- W3Schools. (n.d.). *JavaScript timers*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_timers.asp
