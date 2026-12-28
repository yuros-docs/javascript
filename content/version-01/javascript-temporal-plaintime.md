---
date: 2026-12-27 17:19:00 +0700
title: JavaScript Temporal PlainTime
group: JS Advanced
sorts: 3
terms: Programming, javascript, temporal, plaintime, time
owner: Shofi Naqiyya Zahida
description: About Temporal.PlainTime to make, organize,and time compare in JavaScript.
---
## General
`Temporal.PlainTime` adalah fitur JavaScript untuk menyimpan waktu tanpa tanggal dan zona waktu. Contohnya seperti pukul 10:30:00.

Fitur ini berguna untuk membuat jadwal harian, alarm, jam buka, dan kebutuhan lain yang hanya menggunakan waktu.
## Attributes
### 1. Membuat PlainTime
PlainTime dapat dibuat menggunakan teks atau angka. Jika menggunakan angka, urutannya dimulai dari jam, menit, detik, milidetik, mikrodetik, dan nanodetik.

Contoh:
```
const time = Temporal.PlainTime.from("14:30");
```
PlainTime juga bisa dibuat menggunakan angka.
```
const time = new Temporal.PlainTime(14, 30);
```
### 2. Mendapatkan Waktu Sekarang
`Temporal.Now.plainTimeISO()` digunakan untuk mengambil waktu lokal saat ini.
```
const now = Temporal.Now.plainTimeISO();
```
### 3. Mengambil Bagian Waktu
`PlainTime` memiliki beberapa properti untuk mengambil bagian waktu, seperti jam, menit, detik, milidetik, mikrodetik, dan nanodetik.
```
const time = Temporal.PlainTime.from("14:30:15.123");
let hour = time.hour;
let minute = time.minute;
let second = time.second;
```
### 4. Menambah dan Mengurangi Waktu
`add()` digunakan untuk menambah waktu, sedangkan `subtract()` digunakan untuk mengurangi waktu.

`PlainTime` tidak mengubah nilai waktu awal ketika dilakukan perhitungan.
```
const time = Temporal.PlainTime.from("14:30");
const later = time.add({ minutes: 45 });
const earlier = time.subtract({ hours: 2 });
```
Jika penambahan waktu melewati tengah malam, hasilnya akan kembali dihitung dari pukul 00:00.
### 5. Menghitung Selisih Waktu
`since()` dan `until()` digunakan untuk menghitung selisih antara dua waktu. Kedua metode ini menghasilkan objek `Temporal.Duration.`
### 6. Membandingkan Waktu
`Temporal.PlainTime.compare()` digunakan untuk membandingkan dua waktu.
Hasilnya:
- -1 jika waktu pertama lebih awal.

- 0 jika kedua waktu sama.

- 1 jika waktu pertama lebih akhir.

Untuk membandingkan waktu Temporal, gunakan compare(), bukan operator `==`, `<`, atau `>`.
### 7. Memeriksa Kesamaan Waktu
`equals()` digunakan untuk memeriksa apakah dua objek `PlainTime` memiliki waktu yang sama.
### 8. Properti PlainTime
Beberapa properti yang tersedia pada `PlainTime` adalah:

- `hour`: mengambil nilai jam.

- `minute`: mengambil nilai menit.

- `second`: mengambil nilai detik.

- `millisecond`: mengambil nilai milidetik.

- `microsecond`: mengambil nilai mikrodetik.

- `nanosecond`: mengambil nilai nanodetik.
### 9. Kegunaan PlainTime
`PlainTime` dapat digunakan untuk:

- Jadwal jam buka.

- Alarm.

- Jadwal kegiatan harian.

- Input waktu tanpa tanggal dan zona waktu.

Jika membutuhkan tanggal sekaligus waktu, gunakan `PlainDateTime.`
## Example
### Code snippet 1 - Membuat PlainTime
```
const time = new Temporal.PlainTime(9, 15);
```
### Code snippet 2 - Mendapatkan Waktu Sekarang
```
const now = Temporal.Now.plainTimeISO();
```
### Code snippet 3 - Mengambil Bagian Waktu
```
const time = Temporal.PlainTime.from("10:20:30.123");
let hour = time.hour;
let minute = time.minute;
let second = time.second;
let millisecond = time.millisecond;
let nanosecond = time.nanosecond;
```
### Code snippet 4 - Menambah dan Mengurangi Waktu
```
const time = Temporal.PlainTime.from("09:30");
const later = time.add({ minutes: 30 });
const earlier = time.subtract({ hours: 1 });
```
### Code snippet 5 - Membandingkan Waktu
```
const a = Temporal.PlainTime.from("08:00");
const b = Temporal.PlainTime.from("12:00");
result = Temporal.PlainTime.compare(a, b);
```
## Technical Summary
`Temporal.PlainTime` digunakan untuk mengelola waktu tanpa tanggal dan zona waktu. Fitur ini memiliki beberapa fungsi, seperti membuat waktu, mengambil bagian waktu, menambah dan mengurangi waktu, menghitung selisih, serta membandingkan waktu.

## Reference
W3schools. (n.d.). _JS temporal plaintime._ [W3schools.](https://www.w3schools.com/js/js_temporal_plaintime.asp) 
