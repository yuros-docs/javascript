---
date: 2026-12-28T21:36:13+07:00
title: "JavaScript Temporal Duration"
group: "JavaScript"
sorts: 289
terms: "programing"
owner: hasan sabiq
description: "MRegarding the use of the `Temporal.Duration` object to represent and manipulate time spans in modern JavaScript."
---

## General

Dalam JavaScript modern, objek **`Temporal.Duration`** adalah bagian dari **Temporal API** yang dirancang untuk merepresentasikan **rentang waktu atau durasi**—misalnya 2 jam 30 menit, 5 hari, atau 1 tahun 3 bulan—tanpa terikat pada tanggal atau waktu tertentu.

Berbeda dengan objek `Date` lama yang sering menyulitkan saat melakukan perhitungan selisih atau penjumlahan waktu, `Temporal.Duration` memisahkan setiap satuan waktu secara jelas (tahun, bulan, minggu, hari, jam, menit, detik, milidetik, mikrodetik, dan nanodetik).

Objek ini dapat dibuat menggunakan metode **`Temporal.Duration.from()`** dengan memberikan sebuah objek properti waktu maupun string berformat ISO 8601 (seperti `"PT2H30M"` untuk 2 jam 30 menit).

## Attribute

Berikut adalah atribut, properti, dan metode utama pada `Temporal.Duration`:

* **`Temporal.Duration.from()`**: Membuat objek durasi baru dari sebuah objek properti atau string ISO 8601.
* **`years`, `months`, `weeks`, `days`**: Properti numerik untuk menyimpan durasi satuan kalender.
* **`hours`, `minutes`, `seconds`**: Properti numerik untuk menyimpan durasi satuan jam, menit, dan dwtik.
* **`milliseconds`, `microseconds`, `nanoseconds`**: Properti numerik untuk menyimpan durasi sub-detik dengan presisi sangat tinggi.
* **`add(other)`**: Metode untuk menjumlahkan dua durasi dan menghasilkan objek `Temporal.Duration` baru.
* **`subtract(other)`**: Metode untuk mengurangi suatu durasi dengan durasi lainnya.
* **`negated()`**: Metode untuk membalik tanda durasi (positif menjadi negatif atau sebaliknya).
* **`toString()`**: Metode untuk mengubah objek durasi menjadi stringstandar ISO 8601 (contoh: `P1DT2H`).

## Example

Berikut adalah 5 contoh kode JavaScript sederhana yang berbeda untuk  mengilustrasikan penggunaan `Temporal.Duration`:

### code snipet 1

Membuat durasi waktu menggunakan objek properti dengan `Temporal.Duration.from()`:

```javascript
const durasiBelajar = Temporal.Duration.from({ hours: 2, minutes: 15 });

console.log(durasiBelajar.hours);   // Output: 2
console.log(durasiBelajar.minutes); // Output: 15
```

### code snipet 2

Membuat durasi menggunakan string berformat ISO 8601 (`P` untuk *period*, `T` untuk pemisah *time*):

```javascript
const durasiLiburan = Temporal.Duration.from("P3DT4H30M");

console.log(durasiLiburan.days);    // Output: 3
console.log(durasiLiburan.hours);   // Output: 4
console.log(durasiLiburan.minutes); // Output: 30
```

### code snipet 3

Menjumlahkan dua durasi mengunakan metode `add()`:

```javascript
const sesi1 = Temporal.Duration.from({ hours: 1, minutes: 20 });
const sesi2 = Temporal.Duration.from({ minutes: 35 });
const total = sesi1.add(sesi2);

console.log(total.toString()); // Output: PT1H55M
```

### code snipet 4

Mengurangi durasi menggunakan metode `subtract()`:

```javascript
const waktuTersedia = Temporal.Duration.from({ hours: 3 });
const waktuTerpakai = Temporal.Duration.from({ hours: 1, minutes: 10 });
const sisa = waktuTersedia.subtract(waktuTerpakai);

console.log(sisa.toString()); // Output: PT1H50M
```

### code snipet 5

Menambahkan durasi secara langsung ke objek tanggal (`Temporal.PlainDate`):

```javascript
const tanggalMulai = Temporal.PlainDate.from("2026-12-01");
const durasiProyek = Temporal.Duration.from({ days: 14 });
const tanggalSelesai = tanggalMulai.add(durasiProyek);

console.log(tanggalSelesai.toString()); // Output: 2026-12-15
```

## Security and Privacy

Dalam penggunaan `Temporal.Duration` di JavaScript, terdapat beberapa aspek keamanan dan privasi yang perlu diperhatikan:

* **Sifat *Immutable* (Tidak Daopat Diubah):** Setiap operasi seperti `add()` atau `subtract()` selalu menghasilkan objek baru tanpa mengubah objek asli. Hal ini mencegah perubahan data waktu secara tidak sengaja (*side effect*) yang sering memicu bug logika.
* **Validasi Input String:** Jika menerima string durasi ISO 8601 dari pengguna atau API eksternal, bungkus `Temporal.Duration.from()` di dalam blok `try...catch` agar input yang tidak valid tidak menghentikan aplikasi (*unhandled exception*).

## Technical Summary

Secara teknis, `Temporal.Duration` merupakan bagian dari proposal standar ECMAScript **Temporal** yang dirancang untuk mwnggantikan kelemahan objek `Date`. Format string standarnya mengikuti **ISO 8601** (contoh: `P[n]Y[n]M[n]DT[n]H[n]M[n]S`). Berbeda dengan timestamp milidetik biasa, objek ini menyimpan nilai per komponen secara terpisah dan mendukung presisi hingga nanodetik.

## Spesifications

* **Bahasa:** JavaScript (ECMAScript)
* **Topik:** Representasi & Perhitungan Rentang Waktu (`Temporal.Duration`)
* **Format String:** ISO 8601 Duration Format (`P...T...`)
* **Sifat Objek:** *Immutable* (tidak dapat dimutasi langsung)
* **Standar:** TC39 Temporal API Proposal

## Compability

Berikut adalah tabel kompatibilitas `Temporal.Duration` pada berbagai lingkungan eksekusi JavaScript:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Didukung (Bertahap / Polyfill) | Tersedia pada versi terbaru atau melalui flag/polyfill `@js-temporal/polyfill`. |
| **Mozilla Firefox** | Didukung (Bertahap / Polyfill) | Mendukung Temporal API pada versi modern atau via polyfill. |
| **Apple Safari** | Dalam Pengembangan / Polyfill | Disarankan menggunakan polyfill untuk dukungan lintas versi. |
| **Node.js / Deno / Bun** | Didukung via Polyfill / Eksperimental | Dapat digunakan secara stabil denga `@js-temporal/polyfill`. |

## Reference

- W3Schools. (n.d.). *JavaScript temporal duration*. W3Schools. https://www.w3schools.com/js/js_temporal_duration.asp
