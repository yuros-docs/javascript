---
date: 2026-12-27T09:00:00+07:00
title: "JavaScript Switch Statement"
group: "JavaScript"
sorts: 80
terms: "programming"
owner: Pasha Haikal Rabbaani
description: "Selecting a block of code to execute based on the value of an expression using switch."
---

## General

### Alur Kontrol Switch
Berdasarkan suatu kondisi, `switch` memilih satu atau beberapa blok kode untuk dieksekusi.

`switch` menjalankan blok kode yang cocok dengan sebuah ekspresi.

`switch` sering digunakan sebagai alternatif yang lebih mudah dibaca daripada banyaknya pernyataan `if...else if...else`, terutama saat menangani banyak kemungkinan nilai.


### Sintaks
```javascript
switch(expression) {
  case x:
    // code block
    break;
  case y:
    // code block
    break;
  default:
    // code block
}
```

Cara kerjanya:
* Ekspresi `switch` dievaluasi sebanyak satu kali.
* Nilai dari ekspresi tersebut dibandingkan dengan nilai dari masing-masing `case`.
* Apabila ditemukan kecocokan, blok kode yang terkait akan dieksekusi.
* Jika tidak ada kecocokan, blok kode `default` akan dieksekusi.

**Contoh**
Contoh ini menggunakan angka hari dalam seminggu untuk menghitung nama hari:

```javascript
switch (new Date().getDay()) {
  case 0:
    day = "Sunday";
    break;
  case 1:
    day = "Monday";
    break;
  case 2:
    day = "Tuesday";
    break;
  case 3:
    day = "Wednesday";
    break;
  case 4:
    day = "Thursday";
    break;
  case 5:
    day = "Friday";
    break;
  case 6:
    day = "Saturday";
}
```

>Metode `getDay()` mengembalikan hari dalam seminggu sebagai angka antara 0 dan 6.

(Minggu=0, Senin=1, Selasa=2 ..)


### Kata Kunci `break`

Saat JavaScript mencapai kata kunci `break`, eksekusi akan keluar dari blok `switch`.

Ini akan menghentikan eksekusi di dalam blok `switch`.

Sehingga tidak ada lagi pernyataan di dalam blok `switch` yang akan dijalankan.

Tidak perlu untuk menggunakan `break` pada `case` terakhir. Blok `switch` akan berakhir (berhenti) di sana.

>Kata kunci `break` sangat penting untuk mencegah *"fall-through"*.

>Tanpa `break`, kode akan terus mengeksekusi blok `case` berikutnya (dan blok `default` jika ada) meskipun nilainya tidak cocok dengan ekspresi.


### Kata Kunci `default`
Kata kunci `default` akan menentukan blok kode yang akan dijalankan jika tidak ada `case` yang cocok.

Kata kunci `default` bersifat opsional.

`default` dapat bertindak sebagai cadangan (*fallback*):

**Contoh**
Metode `getDay()` mengembalikan hari dalam seminggu sebagai angka antara 0 dan 6.

Jika hari ini bukan Sabtu (6) maupun Minggu (0), tulis pesan *default*:

```javascript
switch (new Date().getDay()) {
  case 6:
    text = "Today is Saturday";
    break;
  case 0:
    text = "Today is Sunday";
    break;
  default:
    text = "Looking forward to the Weekend";
}
```

Hasil dari `text` adalah:
```text
Looking forward to the Weekend
```

Kasus `default` tidak harus menjadi kasus terakhir di dalam blok `switch`:

**Contoh**
```javascript
switch (new Date().getDay()) {
  default:
    text = "Looking forward to the Weekend";
    break;
  case 6:
    text = "Today is Saturday";
    break;
  case 0:
    text = "Today is Sunday";
}
```

>Jika `default` bukan kasus terakhir di dalam blok `switch`, ingatlah untuk mengakhiri kasus `default` dengan `break`.


### Blok Kode Bersama
Suatu saat jika diinginkan ada beberapa `case` pada `switch` menggunakan kode yang sama.

Pada contoh berikut `case` 4 dan 5 berbagi blok kode yang sama, dan 0 serta 6 berbagi blok kode lainnya:

**Contoh**
```javascript
switch (new Date().getDay()) {
  case 4:
  case 5:
    text = "Soon it is Weekend";
    break;
  case 0:
  case 6:
    text = "It is Weekend";
    break;
  default:
    text = "Looking forward to the Weekend";
}
```


### Detail Switching
Jika ada beberapa `case` yang cocok dengan nilai kasus, `case` pertama yang akan dipilih.

Jika tidak ada `case` yang cocok ditemukan, program akan berlanjut ke label `default`.

Jika tidak ada label `default` yang ditemukan, program akan berlanjut ke pernyataan setelah `switch`.


### Perbandingan Ketat (Strict Comparison)
`Switch` menggunakan perbandingan ketat (`===`).

Nilai harus memiliki tipe data yang sama agar cocok.

Perbandingan ketat hanya akan bernilai *true* jika kedua operan memiliki tipe yang sama.

**Contoh**
Pada contoh ini tidak ada kecocokan untuk `x`:

```javascript
let x = "0";
switch (x) {
  case 0:
    text = "Off";
    break;
  case 1:
    text = "On";
    break;
  default:
    text = "No value found";
}
```

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | JavaScript |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | JS Ternary |
| Materi lanjutan | JS Booleans |
| Tags | -- |

## Example

### Code Snippet 1: Pemilihan Menu Perpustakaan dengan `break`
```javascript
const menu = 2;
let namaMenu;

switch (menu) {
  case 1:
    namaMenu = "Peminjaman Buku";
    break;
  case 2:
    namaMenu = "Pengembalian Buku";
    break;
  case 3:
    namaMenu = "Cek Denda";
    break;
  default:
    namaMenu = "Menu tidak valid";
}

console.log(namaMenu);
```
**Output:**
```text
Pengembalian Buku
```

### Code Snippet 2: Penggunaan `default` Saat Tidak Ada `case` yang Cocok
```javascript
const kodeKelas = "Z";
let keterangan;

switch (kodeKelas) {
  case "A":
    keterangan = "Kelas Pagi";
    break;
  case "B":
    keterangan = "Kelas Siang";
    break;
  default:
    keterangan = "Kode kelas tidak terdaftar";
}

console.log(keterangan);
```
**Output:**
```text
Kode kelas tidak terdaftar
```

### Code Snippet 3: Berbagi Blok Kode untuk Kategori Hari
```javascript
const hari = "Sabtu";
let tipeHari;

switch (hari) {
  case "Senin":
  case "Selasa":
  case "Rabu":
  case "Kamis":
  case "Jumat":
    tipeHari = "Hari Kerja";
    break;
  case "Sabtu":
  case "Minggu":
    tipeHari = "Akhir Pekan";
    break;
  default:
    tipeHari = "Tidak diketahui";
}

console.log(tipeHari);
```
**Output:**
```text
Akhir Pekan
```

### Code Snippet 4: Efek *Fall-Through* Saat `break` Dihapus
```javascript
const tahap = 1;
let log = [];

switch (tahap) {
  case 1:
    log.push("Validasi");
  case 2:
    log.push("Proses");
    break;
  case 3:
    log.push("Selesai");
}

console.log(log.join(" -> "));
```
**Output:**
```text
Validasi -> Proses
```

### Code Snippet 5: Perbandingan Ketat (`===`) pada `switch`
```javascript
const input = "1";
let hasil;

switch (input) {
  case 1:
    hasil = "Cocok dengan angka 1";
    break;
  case "1":
    hasil = "Cocok dengan string '1'";
    break;
  default:
    hasil = "Tidak cocok";
}

console.log(hasil);
```
**Output:**
```text
Cocok dengan string '1'
```

## Technical Summary

--

## Specifications

--

## Compatibility

--

## Reference

- W3Schools. (n.d.). *JavaScript switch statement*. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_switch.asp
