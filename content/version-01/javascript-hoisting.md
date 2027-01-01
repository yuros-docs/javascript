---
date: 2026-12-28T03:00:00+07:00
title: "JavaScript Hoisting"
group: "JavaScript"
sorts: 149
terms: "Programing"
owner: Nayla Izzati
description: "JavaScript hoisting a including variable declarations, initialization, and the behavior of var, let, and const"
---

## General
JavaScript Hosting adalah perilaku baawaan yang memungkinkan variable deklarasi variable dan fungsi diproses sebelum kode dijalankan. Pada variable yang menggunakan ``var``, deklarasi akan diproses terlebih dahulu dan otomatis memiliki nilai awal ``undefined``. Sedangkan, variable yang menggunakan ``let`` dan ``const``, tidak dapat digunakan sebelum deklarasi karena berada dalam kondisi _Temporal Dead Zone_ (TDZ). Selain itu, ``deklarasi fungsi`` mengalami hosting sehingga fungsi dapat dipanggil sebelum penulisan definisinya.

## Attribute
| Atribut | Keterangan |
|---|---|
| ``var``| Kata kunci untuk mendeklarasikan variabel |
|``let`` | Kata kunci untuk mendeklarasikan variabel, tetapi tidak diinisialisasi |
|``const``| Kata kunci untuk mendeklarasikan konstanta, tetapi tidak diinisialisasi |
|``Temporal Dead Zone (TDZ)`` | Periode sejak awal blok hingga variabel let atau const dideklarasikan, ketika variabel belum dapat digunakan |
| ``ReferenceError``| Kesalahan yang terjadi ketika variabel let atau const digunakan sebelum dideklarasikan |
|``undefined`` | Nilai yang diperoleh ketika variabel var sudah dideklarasikan, tetapi belum diinisialisasi |

## Example
###  code snipet 1
    x = 6;
    console.log(x);
    var x;
Variable ``x`` dapat digunakan sebelum deklarasi, karena program memproses dekarasi ``var`` terlebih dahulu. Hasil yang ditampilkan adalah 6.
   
###  code snipet 2
    var x = 6;
    var y = 7;
    console.log(x + " " + y)
Deklarasi dan inisialisasi variable menggunakan ``var``, nilai variable dapat digunakan setelah diberikan nilai.
###  code snipet 3
     console.log(name);
     let name = "Jungwon";
Meskipun deklarasi ``let`` mengalami hoisting, variable tidak dapat diakses sebelum baris deklarasi dijalankan. Kondisi yang di alami oleh variable disebut denga ``Temporal Dead Zone (TDZ)``. Oleh karena itu, kode menghasilkan ``ReferenceError``.
   
###  code snipet 4
    console.log(nilai);
    const nilai = 85;
Deklarasi ``cosnt`` tidak dapat diakses sebelum proses inisialisasi dilakukan. Variable yang dipanggil sebelum deklarasi menghasilkan ``ReferenceError``.
###  code snipet 5
    salam();
    function salam() {
      console.log("Halo, selamat pagi");
Fungsi yang dibuat menggunakan ``function declaration`` dapat dipanggil sebelum penulisan definisinya. Hal ini terjadi karena deklarasi fungsi diproses sebelum eksekusi kode sehingga fungsi dapat langsung digunakan.

## Security and Privacy
JavaScript Hoisting tidak berkaitan dengan keamanan dan privasi secara langsung.

## Technical Summary
Hoisting adalah perilaku JavaScript dalam memproses deklarasi sebelum kode ekseskusi. Perilakunya berbeda berdasarkan jenis deklarasi, yaitu ``var`` hoisting dan diinisialisasi dengan undefined. ``let``  hoisting, namun tidak diinisialisasi sebelum deklarasi. ``const``  hoisting, namun tidak diinisialisasi sebelum deklarasi.``Function declaration`` Dapat dipanggil sebelum definisnya di tuliskan.

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang ditetapkan dalam dokumentasi

## Compability
JavaScript Hoisting merupakan bagian dari mekanisme bahasa JavaScript dan dapat digunakan bersama teknologi yang mendukung eksekusi JavaScript.
| Teknologi | Kompabilitas |
| --- | --- |
| HTML | Dapat digunakan melalui elemen <script> untuk menjalankan kode JavaScript pada halaman website |
| Node.js | Mendukung ekseskusi JavaScript beserta mekanisme hoisting |

## Reference
W3Schools. (n.d.). JavaScript hoisting. Retrieved 28 December 2026, from https://www.w3schools.com/js/js_hoisting.asp
