---
date: 2026-12-28T21:35:00+07:00
title: "JavaScript Temporal PlainMonthDay"
group: "JavaScript"
sorts: 298
terms: "programing"
owner: hasan sabiq
description: "Regarding the use of the `Temporal.PlainMonthDay` object to represent a recurring month and day—without a year—in modern JavaScript."
---

## General

Dalam JavaScript modern, objek **`Temporal.PlainMonthDay`** adalah bagian dari **Temporal API** yang digunakan untuk merepresentasikan **bulan dan tanggal** tanpa terikat pada tahun tertentu. Objek ini sangat cocok untuk tanggal-tanggal yang berulang setiap tahun, seperti hari ulang tahun, hari libur nasional, atau peringatan tahunan.

Berbeda dengan objek `Date` tradisional yang selalu mewajibkan adanya komponen tahun dan zona waktu, `Temporal.PlainMonthDay` memfokuskan perhatian hanya pada pasangan bulan dan hari (misalnya `12-25` untuk Natal atau `08-17` untuk HariKemerdekaan).

Kita dapat membuat objek ini menggunakan metode **`Temporal.PlainMonthDay.from()`** dengan memasukkan objek properti (`monthCode` dan `day`) atau string berformat ISO 8601 (seperti `"08-17"` atau `"--08-17"`).

## Attribute

Berikut adalah atribut, properti, dan metode utama yang berkaitan dengan `Temporal.PlainMonthDay`:

* **`Temporal.PlainMonthDay.from()`**: Membuat instans `Temporal.PlainMonthDay` dari objek konfigurasi atau string ISO 8601.

* **`monthCode`**: Kode string yang merepresentasikan bulan dalam sistwm kalender (contoh: `"M08"` untuk Agustus).

* **`day`**: Angka yang menunjukkan tanggal dalam bulan tersebut (contoh: `17`).

* **`calendarId`**: Mengidentifikasi sistem kalender yang digunakan (bawaannya `"iso8601"`).

* **`toPlainDate(options)`**: Menggabungkan bulan-tanggal ini dengan tahun tertentu (melalui `{ year }`) untuk menghusilkan objek `Temporal.PlainDate`.

* **`toJSON()` / `toString()`**: Mengonversi objek menjadi representasi string standar.

* **`equals(other)`**: Membandingkan apakah dua objek `Temporal.PlainMonthDay` mewakili bulan dan tanggal yang sama.

## Example

Berikut adalah 5 contoh kode JavaScript sederhana yang berbeda untuk menilustrasikan penggunaan `Temporal.PlainMonthDay`:

### code snipet 1

Membuat objek bulan-tanggal menggunakan string format `MM-DD`:

```javascript
const hariKemerdekaan = Temporal.PlainMonthDay.from("08-17");

console.log(hariKemerdekaan.monthCode); // Output: M08
console.log(hariKemerdekaan.day);       // Output: 17
```

### code snipet 2

Membuat objek bulan-tanggal menggunakan objek properti:

```javascript
const ulangTahunAni = Temporal.PlainMonthDay.from({
  monthCode: "M05",
  day: 12
});

console.log(ulangTahunAni.toString()); // Output: 05-12
```

### code snipet 3

Mengonversi `Temporal.PlainMonthDay` menjadi tanggal lengkap pada tuhun tertentu dengan `toPlainDate()`:

```javascript
const tanggalGajian = Temporal.PlainMonthDay.from("12-25");
const jadwal2027 = tanggalGajian.toPlainDate({ year: 2027 });

console.log(jadwal2027.toString()); // Output: 2027-12-25
```

### code snipet 4

Membandingkan dua tanggal tahunan menggunakan `equals()`:

```javascript
const liburA = Temporal.PlainMonthDay.from("01-01");
const liburB = Temporal.PlainMonthDay.from({ monthCode: "M01", day: 1 });

console.log(liburA.equals(liburB)); // Output: true
```

### code snipet 5

Menyimpan daftar acara tahunan sederhana dan mencetak kode bulannya:

```javascript
const acaraTahunan = [
  Temporal.PlainMonthDay.from("02-14"),
  Temporal.PlainMonthDay.from("10-28"),
  Temporal.PlainMonthDay.from("12-31")
];

for (const acara of acaraTahunan) {
  console.log(`Tanggal: ${acara.toString()} | Bulan: ${acara.monthCode}`);
}
```

## Security and Privacy

Dalam penggunaan `Temporal.PlainMonthDay` di JavaScript, terdapat beberapa pertimbangan keamanan dan privasi:

* **Privasi Data Tanggal Lahir:** Menyimpan hanya bulan dan harri (tanpa tahun) membantu mengurangi eksposur informasi sensitif bila tidak diperlukan, meskipun tetap perlu dijaga sesuai kebijakan privasi aplikasi.

* **Sifat *Immutable*:** Objek ini tidak dapat diubah secara langsung setelah dibuat, sehingga mengurangi risiko modifikasi data jadwal secara tidak sengaja.

* **Penanganan Input Tidak Valid:** Parsing string atau objek yang tidak sesuai aturan kalender dapat memicu `RangeError` atau `TypeError`, sehingga validasi atau blok `try...catch` dianjurkan saat memproses input eksternal.

## Technical Summary

Secara teknis, `Temporal.PlainMonthDay` adalah tipe nilai kalender tanpa *time zone* (*plain/wall-clock semantics*) dalam proposal ECMAScript **Temporal**. Objek ini menyimpan informasi bulan berbasis `monthCode` agar konsisten di berbagai sistem kalender (termasuk kalender lunar atau non-Gregorian), serta mendukung konversi eksplisit ke `Temporal.PlainDate` ketika konteks tahun dibituhkan.

## Spesifications

* **Bahasa:** JavaScript (ECMAScript)

* **Topik:** Representasi Bulan & Tanggal Tanpa Tahun (`Temporal.PlainMonthDay`)

* **Kalender Bawaan:** ISO 8601 (`iso8601`)

* **Sifat Objek:** *Immutable* (tidak dapat dimutasi langsung)

* **Standar:** TC39 Temporal API Proposal

## Compability

Berikut adalah tabel kompatibilitas `Temporal.PlainMonthDay` pada berbagai lingkungan eksekusi JavaScript:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Didukung (Bertahap / Polyfill) | Tersedia pada versi terbaru atau melalui polyfill seperti `@js-temporal/polyfill`. |
| **Mozilla Firefox** | Didukung (Bertahap / Polyfill) | Mendukung Temporal API pada rilis modern atau via polyfill. |
| **Apple Safari** | Dalam Pengembangan / Polyfill | Disarankan menggunakan polyfill untuk kompatibilitas lintas versi. |
| **Node.js / Deno / Bun** | Didukung via Polyfill / Eksperimental | Dapat digunakan secara stabil dengan `@js-temporal/polyfill`. |

## Reference

- W3Schools. (n.d.). *JavaScript temporal plainmonthday*. W3Schools. https://www.w3schools.com/js/js_temporal_plainmonthday.asp
