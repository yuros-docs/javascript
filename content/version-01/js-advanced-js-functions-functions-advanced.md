---
date: 2026-12-29T02:37:00+07:00
title: "JavaScript Advanced Functions"
group: "JavaScript"
sorts: 256
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Peta jalan pembelajaran untuk fungsi-fungsi JavaScript tingkat lanjut, yang mencakup definisi fungsi, callback, pengendalian this (call, apply, bind), IIFE, closure, serta referensi fungsi."
---

## General
Halaman ini adalah peta belajar. Materinya cocok dipelajari setelah memahami dasar fungsi: pemanggilan, parameter, nilai kembali, function expression, dan arrow function.

| Tahap | Materi | Isi |
|---|---|---|
| 1 | Definisi fungsi | Deklarasi, expression, arrow, dan konstruktor `Function` |
| 2 | Callback | Fungsi yang dikirim sebagai argumen lalu dipanggil kemudian |
| 3 | `this` | Nilainya ditentukan oleh cara fungsi dipanggil, terutama pada objek |
| 4 | `call()` | Memanggil fungsi dengan `this` pilihan, argumen ditulis satu per satu |
| 5 | `apply()` | Sama, tetapi argumen berbentuk array |
| 6 | `bind()` | Menyiapkan fungsi dengan `this` tetap untuk dijalankan nanti |
| 7 | IIFE | Fungsi yang langsung menjalankan dirinya |
| 8 | Closure | Fungsi yang tetap mengingat variabel setelah fungsi luarnya selesai |
| 9 | Referensi fungsi | Method dan properti objek fungsi |

## Attributes
Prasyarat: dasar fungsi JavaScript. Tiap tahap punya halaman tersendiri yang tidak termasuk dalam dokumen ini.

## Example
**1. Berbagai definisi fungsi**
```javascript
function tambah(a, b) { return a + b; }
const kurang = function (a, b) { return a - b; };
const kali = (a, b) => a * b;
```
**2. Callback**
```javascript
function proses(nama, selesai) {
  selesai("Halo, " + nama);
}
proses("Ani", (pesan) => console.log(pesan));
```
**3. call, apply, bind**
```javascript
function salam(sapa, tanda) {
  return sapa + " " + this.nama + tanda;
}
const orang = { nama: "Budi" };
salam.call(orang, "Hai", "!");
salam.apply(orang, ["Hai", "!"]);
const nanti = salam.bind(orang, "Hai");
nanti("?");
```
**4. IIFE**
```javascript
(function () {
  console.log("Langsung jalan");
})();
```
**5. Closure**
```javascript
function penghitung() {
  let n = 0;
  return () => ++n;
}
const hitung = penghitung();
hitung(); // 1
hitung(); // 2
```

## Security dan Privacy
Closure dan IIFE dapat menyembunyikan variabel dari scope global, tetapi bukan tempat aman untuk menyimpan rahasia di browser. Hindari konstruktor `Function` dengan input pengguna karena berisiko menjalankan kode berbahaya, mirip `eval()`.

## Technical Summary
Mencakup definisi fungsi, callback, pengendalian `this`, IIFE, closure, dan referensi fungsi.

## Specification
Mengikuti ECMAScript. Arrow function hadir sejak ES2015.

## Compatibility
Didukung browser modern dan Node.js.

## Referensi
W3Schools, *JavaScript Advanced Functions*: https://www.w3schools.com/js/js_function_advanced.asp