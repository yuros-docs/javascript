---
date: 2026-12-28T09:45:00+07:00
title: "JavaScript Get Date "
group: "javascript get date"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Method untuk mengambil tahun, bulan, tanggal, hari, dan waktu dari object Date."
---

## General

Di JavaScript, object tanggal dibuat dengan new Date(). Kalau tidak diisi apa-apa, hasilnya tanggal dan waktu saat itu. Method get dipakai untuk mengambil bagian tertentu dari object tersebut.

Waktu di dalam object Date tidak berjalan, jadi nilainya tetap sama seperti saat object itu dibuat.

## Attribute

| Method | Kegunaan |
| --- | --- |
| getFullYear() | Mengambil tahun, 4 angka |
| getMonth() | Mengambil bulan (0-11), Januari itu 0 |
| getDate() | Mengambil tanggal (1-31) |
| getDay() | Mengambil hari (0-6), Minggu itu 0 |
| getHours() | Mengambil jam (0-23) |
| getMinutes() | Mengambil menit (0-59) |
| getSeconds() | Mengambil detik (0-59) |
| getMilliseconds() | Mengambil milidetik (0-999) |
| getTime() | Jumlah milidetik sejak 1 Januari 1970 |
| Date.now() | Jumlah milidetik sejak 1 Januari 1970 untuk saat ini |

## Example

Berikut lima contoh penerapan method get.

###  code snipet 1

Waktu Absen

```javascript
const checkIn = new Date(2026, 11, 28, 8, 5);

const hour = String(checkIn.getHours()).padStart(2, "0");
const minute = String(checkIn.getMinutes()).padStart(2, "0");

console.log(`Absen pukul ${hour}.${minute}`);
```

Output:

```
Absen pukul 08.05
```

###  code snipet 2

Format Tanggal

```javascript
const date = new Date(2026, 11, 28);
const month = date.getMonth() + 1;

console.log(`${date.getDate()}/${month}/${date.getFullYear()}`);
```

Output:

```
28/12/2026
```

###  code snipet 3

Nama Hari

```javascript
const days = ["Minggu", "Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu"];
const date = new Date(2026, 11, 28);

console.log(`Hari ${days[date.getDay()]}`);
```

Output:

```
Hari Senin
```

###  code snipet 4

Hitung Umur

```javascript
const birth = new Date(2006, 4, 10);
const today = new Date(2026, 11, 28);

let age = today.getFullYear() - birth.getFullYear();
const birthday = new Date(today.getFullYear(), birth.getMonth(), birth.getDate());

if (today < birthday) {
  age--;
}

console.log(`Umur: ${age} tahun`);
```

Output:

```
Umur: 20 tahun
```

###  code snipet 5

Sisa Hari Pengumpulan

```javascript
const today = new Date(2026, 11, 28);
const deadline = new Date(2026, 11, 31);

const diff = deadline.getTime() - today.getTime();
const days = Math.round(diff / (1000 * 60 * 60 * 24));

console.log(`Sisa ${days} hari`);
```

Output:

```
Sisa 3 hari
```

## Security and Privacy

Tanggal dari new Date() mengikuti jam di perangkat pengguna, yang bisa diubah. Untuk hal penting seperti batas waktu atau absen, waktunya perlu dicek di server.

## Technical Summary

Method get menghasilkan waktu lokal. Ada juga versi UTC seperti getUTCDate(), getUTCHours(), dan getUTCMonth(). Method lama getYear() sudah usang, jadi pakai getFullYear().


## Spesifications

| Item | Keterangan |
| --- | --- |
| Bahasa | JavaScript |
| Object | Date |
| Standar | ECMAScript |

## Compability

| Lingkungan | Keterangan |
| --- | --- |
| Browser | Method get pada Date didukung semua browser |
| Node.js | Bisa dijalankan langsung |

## Reference

- MDN Web Docs. (n.d.). Date. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date
- W3Schools. (n.d.). JavaScript get date methods. https://www.w3schools.com/js/js_date_methods.asp
