---
date: 2026-12-29T14:00:00+07:00
title: JavaScript Date Methods
group: javascript
sorts: 21
terms:
  - programing
owner:
  - Ammadhita Aurelia Putri
description: An explanation of JavaScript Date methods and properties for retrieving, modifying, and displaying date and time information.
---

## General

JavaScript menyediakan berbagai metode dan properti `Date` yang digunakan untuk mengelola informasi tanggal dan waktu. Metode-metode tersebut memungkinkan pengguna mengambil bagian tertentu dari tanggal, seperti hari, bulan, tahun, jam, menit, dan detik. Selain mengambil informasi, metode `Date` juga dapat digunakan untuk mengubah nilai tanggal dan waktu sesuai kebutuhan. Setiap metode memiliki fungsi yang berbeda, sehingga pengguna dapat memilih metode berdasarkan informasi yang ingin diperoleh atau diubah.

Metode `Date` dapat dikelompokkan menjadi beberapa jenis, yaitu metode `get` untuk mengambil informasi tanggal dan waktu, metode `set` untuk mengubah nilainya, serta metode untuk mengubah objek tanggal menjadi bentuk teks. JavaScript juga menyediakan metode UTC yang digunakan untuk mengambil atau mengatur tanggal berdasarkan waktu universal. Selain itu, terdapat metode seperti `now()` dan `parse()` yang berhubungan dengan perhitungan waktu dalam milidetik sejak 1 Januari 1970.

## Attribute

| Atribut / Metode | Fungsi |
|---|---|
| `Date` | Objek JavaScript yang digunakan untuk menyimpan dan mengelola tanggal serta waktu. |
| `new Date()` | Digunakan untuk membuat objek tanggal baru. |
| `getDate()` | Mengambil tanggal dalam bulan dengan rentang nilai 1–31. |
| `getDay()` | Mengambil hari dalam satu minggu dengan rentang nilai 0–6. |
| `getFullYear()` | Mengambil nilai tahun. |
| `getHours()` | Mengambil jam dengan rentang nilai 0–23. |
| `getMinutes()` | Mengambil menit dengan rentang nilai 0–59. |
| `getSeconds()` | Mengambil detik dengan rentang nilai 0–59. |
| `getMilliseconds()` | Mengambil milidetik dengan rentang nilai 0–999. |
| `getMonth()` | Mengambil bulan dengan rentang nilai 0–11. |
| `getTime()` | Mengambil jumlah milidetik sejak 1 Januari 1970. |
| `getTimezoneOffset()` | Mengambil perbedaan waktu antara UTC dan waktu lokal dalam satuan menit. |
| `getUTC()` | Kumpulan metode untuk mengambil informasi tanggal dan waktu berdasarkan waktu universal. |
| `setDate()` | Mengubah tanggal dalam suatu bulan. |
| `setFullYear()` | Mengubah nilai tahun. |
| `setMonth()` | Mengubah nilai bulan. |
| `setHours()` | Mengubah nilai jam. |
| `setMinutes()` | Mengubah nilai menit. |
| `setSeconds()` | Mengubah nilai detik. |
| `setMilliseconds()` | Mengubah nilai milidetik. |
| `setTime()` | Mengatur tanggal berdasarkan jumlah milidetik sejak 1 Januari 1970. |
| `toDateString()` | Mengubah bagian tanggal menjadi teks yang mudah dibaca. |
| `toTimeString()` | Mengubah bagian waktu menjadi teks. |
| `toISOString()` | Mengubah tanggal menjadi teks dengan format standar ISO. |
| `toUTCString()` | Mengubah objek tanggal menjadi teks berdasarkan waktu universal. |
| `toLocaleString()` | Mengubah tanggal dan waktu menjadi teks sesuai aturan lokal. |
| `now()` | Mengambil jumlah milidetik sejak 1 Januari 1970 berdasarkan waktu saat ini. |
| `parse()` | Membaca teks tanggal dan mengembalikan jumlah milidetik sejak 1 Januari 1970. |

## Example

### Code Snippet 1 – Mengambil Tanggal, Bulan, dan Tahun

Contoh ini menggunakan metode `getDate()`, `getMonth()`, dan `getFullYear()` untuk mengambil informasi tanggal, bulan, dan tahun dari sebuah objek `Date`. Perlu diperhatikan bahwa nilai bulan dimulai dari 0, sehingga Januari memiliki nilai 0.

```javascript
const date = new Date(2024, 0, 15);

console.log("Tanggal:", date.getDate());
console.log("Bulan:", date.getMonth());
console.log("Tahun:", date.getFullYear());
```

**Output:**
```text
Tanggal: 15
Bulan: 0
Tahun: 2024
```

### Code Snippet 2 – Mengambil Informasi Jam dan Menit

Contoh ini memperlihatkan penggunaan metode `getHours()`, `getMinutes()`, dan `getSeconds()` untuk mendapatkan informasi waktu dari objek `Date`.

```javascript
const date = new Date(2024, 0, 15, 10, 30, 45);

console.log("Jam:", date.getHours());
console.log("Menit:", date.getMinutes());
console.log("Detik:", date.getSeconds());
```

**Output:**
```text
Jam: 10
Menit: 30
Detik: 45
```

### Code Snippet 3 – Mengubah Tanggal dan Tahun

Contoh ini menggunakan metode `setDate()` dan `setFullYear()` untuk mengubah tanggal serta tahun pada objek `Date`.

```javascript
const date = new Date(2024, 0, 15);

date.setDate(20);
date.setFullYear(2025);

console.log(date.toDateString());
```

**Output:**
```text
Mon Jan 20 2025
```

### Code Snippet 4 – Mengubah Tanggal Menjadi Format ISO

Contoh ini menggunakan metode `toISOString()` untuk mengubah objek tanggal menjadi teks dengan format standar ISO. Hasilnya menggunakan waktu UTC.

```javascript
const date = new Date("2024-01-15T10:30:00Z");

console.log(date.toISOString());
```

**Output:**
```text
2024-01-15T10:30:00.000Z
```

### Code Snippet 5 – Mengambil Waktu dalam Milidetik

Contoh ini menggunakan metode `getTime()` untuk mengetahui jumlah milidetik yang telah berlalu sejak 1 Januari 1970 berdasarkan tanggal yang ditentukan.

```javascript
const date = new Date("1970-01-02T00:00:00Z");

console.log(date.getTime());
```

**Output:**
```text
86400000
```

## Security and Privacy

Dalam menggunakan metode Date, pengguna sebaiknya memastikan format tanggal dan waktu yang dimasukkan sudah sesuai agar tidak terjadi kesalahan saat mengambil, mengubah, atau menampilkan informasi tanggal.

## Technical Summary

Date Methods merupakan kumpulan metode JavaScript untuk mengelola informasi tanggal dan waktu. Metode `get` digunakan untuk mengambil nilai tanggal dan waktu, sedangkan metode `set` digunakan untuk mengubahnya. Selain itu, terdapat metode konversi seperti `toDateString()`, `toISOString()`, dan `toUTCString()` untuk mengubah objek tanggal menjadi teks. JavaScript juga menyediakan metode `now()` dan `parse()` untuk memperoleh nilai waktu dalam milidetik.

## Spesifications

- **Programming Language:** JavaScript
- **Main Topic:** Date Methods and Properties
- **Main Object:** `Date`
- **Date Creation:** `new Date()`
- **Get Methods:** Mengambil informasi tanggal dan waktu.
- **Set Methods:** Mengubah informasi tanggal dan waktu.
- **UTC Methods:** Mengelola tanggal dan waktu berdasarkan waktu universal.
- **Conversion Methods:** Mengubah objek tanggal menjadi bentuk teks.
- **Time Calculation:** Menggunakan milidetik sejak 1 Januari 1970.
- **Main Purpose:** Mengambil, mengubah, dan menampilkan informasi tanggal serta waktu.

## Compability

| Kelompok Metode | Fungsi |
|---|---|
| Get Methods | Mengambil informasi tanggal dan waktu. |
| Set Methods | Mengubah nilai tanggal dan waktu. |
| UTC Methods | Mengambil atau mengubah tanggal berdasarkan waktu universal. |
| Conversion Methods | Mengubah objek Date menjadi teks. |
| Time Methods | Menghitung waktu dalam satuan milidetik. |

## Reference

- W3Schools. (n.d.). *JavaScript date reference*. https://www.w3schools.com/js/js_date_reference.asp
