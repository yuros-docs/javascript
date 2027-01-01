---
date: "2026-12-28T08:00:00+07:00"
title: "JavaScript Debugging Breakpoints"
group: "JavaScript"
sorts: "31"
terms: "Programing"
owner: "Nayla Izzati"
description: "JavaScript debugging breakpoints including pausing code execution"
---

## General
Debugging Breakpoints digunakan untuk menghentikan ekseskusi kode pada baris tertentu, breakpoits dapat diatur melalui Browser. Ketika eksekusi kode berhenti, pengembang dapat memeriksa nilai variable, menjalankan kode baris demi baris, dan melanjutkan kembali eksekusi program setelah pemeriksaan selesai.

## Attribute
| Attributes | Keterangan |
|---|---|
| Breakpoint | Titik henti sementara pada baris kode JavaScript tertentu |
| Developer Tools | Fitur pada browser yang digunakan untuk mengatur breakpoint dan memeriksa kode |
| Sources Tab | Bagian developer tools untuk melihat dan mengatur breakpoint pada kode JavaScripts |
| debugger | Kata kunci yang digunakan untuk menghentikan sementara ekseskusi kode |
| Step Over | Menjalankan baaris kode berikutnya tanpa masuk ke dalam fungsi |
| Step Into | Masuk ke dalam fungsi yang sedang di panggil |
| Step Out | Keluar dari fungsi yang sedang dijalankan |
| Scope Panel | Menampilkan variable yang tersedia pada posisi eksekusi |
| Watch Panel | Memantau perubahan nilai variabel selama proses debugging |


## Example
###  code snipet 1
```javascript
    function add(a, b) {
        let result = a + b;
        return result;
    }
    document.getElementById("demo").innerHTML = add(20, 10);
    document.getElementById("demo").innerHTML = add(20, 50);
fungsi ``add()`` untuk menjumlah dua angka, breakpoint dapat dipasang pada baris ``let result = a + b;`` untuk memeriksa nilai yang sedang di proses.
```

###  code snipet 2
```javascript
    let x = 20 * 5;
    debugger
    document.getElementById("demo").innerHTML = x;
kata kunci ``debugger`` digunakan untuk menghentikan sementara eksekusi kode sehingga nilai variable ``x`` dapat diperiksa sebelum ditampilkan.
```

###  code snipet 3
```javascript
    let x = 10;
    let y = 20;
    let result = x + y;

    document.getElementById("demo").innerHTML = result;
Step over digunakan untuk menjalankan kode baris demi baris tanpa masuk ke dalam fungsi yang dipanggil.
```

###  code snipet 4
```javascript
    function multiply(a, b) {
    let result = a * b;
    return result;
    }
    let total = multiply(5, 4);
    document.getElementById("demo").innerHTML = total;
Step into digunakan untuk masuk kedalam fungsi ``multiply``, sedangkan step out digunakan untuk keluar dari fungsi dan kembali ke kode pemanggil.
```

###  code snipet 5
```javascript
    let x = 15;
    function test() {
        let y = 10;
        let result = x + y;
        console.log(result);
    }
    test();
```
Scope Panel digunakan untuk memeriksa variabel global x dan variabel lokal y. Sementara itu, Watch Panel dapat digunakan untuk memantau perubahan nilai variabel ketika kode dijalankan.

## Security and Privacy
Debugging Breakpoints tidak berkaitan dengan keamananan dan privasi secara langsung

## Technical Summary
JavaScript Debugging Breakpoints merupakan salah satu cara untuk memeriksa kesalahan pada kode dengan menghentikan sementara proses jalannya program di baris tertentu. Fitur ini didukung oleh beberapa fungsi, seperti debugger, Step Over, Step Into, Step Out, Scope Panel, dan Watch Panel. Melalui Browser, pengembang dapat melihat nilai variabel dan memeriksa jalannya kode secara bertahap. Dengan begitu, kesalahan dalam program akan lebih mudah ditemukan karena setiap proses dapat diperiksa secara langsung.

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang ditetapkan dalam dokumentasi

## Compatibility
| Teknologi | Kompatibilitas |
| --- | --- |
| Browser Developer Tools | JavaScript Debugging Breakpoints digunakan melalui fitur Developer Tools pada browser. Pengguna dapat mengaksesnya dengan menekan tombol F12, kemudian membuka tab Sources untuk mengatur breakpoint. |

## Reference
W3Schools. (n.d.). JavaScript debugging breakpoints. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_debugging_breakpoints.asp
