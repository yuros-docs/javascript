---
date: 2026-12-28T11:00:00+07:00
title: "JavaScript Debugging Reference"
group: "JavaScript"
sorts: 35
terms: "Programing"
owner: Nayla Izzati
description: "A reference guide to JavaScript Console methods for displaying messages, inspecting objects, grouping logs, tracking execution time, and identify error"
---

## General
JavaScript Debugging Reference adalah referensi yang membahas metode console dalam JavaScript. Metode tersebut membantu debugging dengan menampilkan pesan, memeriksa objek, mengelompokkan informasi, menghitung jumlah pemanggilan, serta melacak waktu eksekusi program. 

## Attribute
| Atribut | Keterangan |
|---|---|
|``console.assert()`` |	Menampilkan pesan hanya ketika kondisi yang diberikan bernilai false |
|``console.clear()`` |	Menghapus seluruh isi Console |
|``console.dir()`` | Menampilkan daftar properti objek |
|``console.count()`` |	Menampilkan jumlah berapa kali pemanggilan metode tersebut dilakukan |
|``console.error()`` |	Menampilkan pesan kesalahan pada Console |
|``console.group()`` |	Membuat kelompok pesan baru di dalam Console |
|``console.groupCollapsed()`` |	Membuat kelompok pesan baru dalam keadaan tertutup |
|``console.groupEnd()`` | Mengakhiri kelompok pesan yang sedang aktif|
|``console.info()``| Menampilkan pesan informasi pada Console |
|``console.log()`` | Menampilkan pesan umum, nilai variabel, atau objek pada Console |
|``console.table()`` | Menampilkan data dalam bentuk tabel |
|``console.time()`` | Memulai penghitungan waktu untuk mengukur durasi suatu operasi |
|``console.timeEnd()`` |	Menghentikan penghitungan waktu yang sebelumnya dimulai menggunakan ``console.time()`` |
|``console.trace()`` |	Menampilkan stack trace untuk melacak urutan pemanggilan fungsi |
|``console.warn()`` |	Menampilkan pesan peringatan pada Console |


## Example
###  code snipet 1
```javascript
    console.error("Something went wrong!");
output: Something went wrong!
```

###  code snipet 2
```javascript
  console.warn("This is a warning!");
output: This is a warning!
```

###  code snipet 3
```javascript
    const books = [
        {title: "Laskar Pelangi", author: "Andrea Hirata"},
        {title: "Bumi", author: "Tere Liye"},
        {title: "Laut Bercerita", author: "Leila S. Chudori"}
    ];
    console.table(books);
output: berbentuk tabel dengan isi tittle berupa judul buku dan author
```

###  code snipet 4
```javascript
    let name = "Jake";
    console.log("My name is " + name);
output: My name is Jake
```

###  code snipet 5
```javascript
    console.log("Berita Acara");
    console.clear();
    console.log("Console has been cleared");
output: Console has been cleared
    console.clear() digunakann untuk menghapus pesan yang sebelumnya ditampilkan oleh konsol. Yang ditampilkan yaitu Console has been cleared
```

## Security and Privacy
Debugging reference tidak berkaitan dengan keamananan dan privasi secara langsung

## Technical Summary
JavaScript Debugging Reference merupakan referensi yang berisi kumpulan metode Console untuk membantu proses debugging. Metode tersebut digunakan untuk menampilkan pesan, memberikan peringatan dan informasi kesalahan, memeriksa objek, mengelompokkan pesan, menghitung jumlah pemanggilan, serta mengukur waktu eksekusi program.

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang ditetapkan dalam dokumentasi

## Compatibility
| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference
W3Schools. (2025). JavaScript debugging reference. W3Schools. Retrieved 28 December 2026, from https://www.w3schools.com/js/js_debugging_reference.asp
