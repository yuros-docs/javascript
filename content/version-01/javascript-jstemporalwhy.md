---
date: 2026-12-29 10:00:00 +0700
title: JavaScript Temporal Why?
group: JS Temporal
sorts: 305
terms: programing
owner: Salma Talitha Hidayat
description: Reasons for using Temporal instead of Date in JavaScript
---

## General

### Masalah pada Date

Penomoran bulan pada `Date` dimulai dari nol, sehingga bisa membingungkan. Metode `Date` juga mengubah objek yang sama (mutasi), sehingga tanggal awal bisa hilang.

### Apa yang Ditawarkan Temporal?

Temporal memungkinkan pengelolaan tanggal dan waktu dengan cara yang lebih jelas dan aman. `Date` hanya memiliki satu jenis objek, sedangkan Temporal menyediakan objek terpisah sesuai kebutuhan.

### Aman terhadap Daylight Saving Time (DST)

`ZonedDateTime` memahami zona waktu dan perubahan waktu lokal, sehingga mencegah kesalahan selisih 1 jam saat terjadi transisi DST.

### Mengikuti Standar RFC 5545

RFC 5545 adalah standar industri untuk pertukaran informasi kalender dan penjadwalan, yang memungkinkan sistem seperti Google Calendar, Apple Calendar, dan Microsoft Outlook saling berkomunikasi. Temporal memakai aturannya untuk menyesuaikan perhitungan tanggal terkait DST.

### Kapan Menggunakan Temporal?

- Memerlukan dukungan zona waktu yang tepat
- Memerlukan aritmetika tanggal yang aman
- Perlu menghindari bug terkait DST
- Menginginkan kode yang mudah diprediksi dan dibaca

## Attribute

| Objek | Isi | Kegunaan |
|---|---|---|
| `Instant` | Momen tepat dalam UTC | Timestamp dan perbandingan |
| `PlainDate` | Tanggal saja | Tanggal lahir dan kalender |
| `PlainDateTime` | Tanggal dan waktu | Penjadwalan lokal |
| `ZonedDateTime` | Tanggal, waktu, dan zona waktu | Aplikasi yang memperhatikan zona waktu |

Objek Temporal bersifat *immutable*: tidak bisa diubah setelah dibuat, dan operasinya menghasilkan nilai baru.

## Example

### code snipet 1

Bulan pada `Date` dimulai dari nol.

```javascript
// Bulan 5 adalah Juni
let d = new Date(2026, 5, 17);
```

### code snipet 2

`Date` mengubah objek aslinya.

```javascript
let d = new Date(2026, 5, 17);

// Menambahkan 7 hari, tanggal awal hilang
d.setDate(d.getDate() + 7);
```

### code snipet 3

Menambahkan durasi dengan Temporal.

```javascript
const today = Temporal.Now.plainDateISO();
const nextWeek = today.add({ days: 7 });
```

### code snipet 4

Membuat objek `Date` untuk waktu sekarang.

```javascript
let d = new Date();
```

### code snipet 5

Tanggal awal tidak berubah.

```javascript
const start = Temporal.PlainDate.from("2026-06-17");
const end = start.add({ days: 7 });

console.log(start.toString()); // 2026-06-17
console.log(end.toString());   // 2026-06-24
```

## Security and Privacy

Materi ini tidak berdampak langsung pada keamanan. Zona waktu pengguna dapat memberi petunjuk lokasinya, jadi simpan hanya jika diperlukan.

## Technical Summary

Temporal memisahkan jenis tanggal dan waktu ke objek yang berbeda, tidak mengubah nilai asli, dan mendukung zona waktu.

## Spesifications

- Aritmetika tanggal: aturan RFC 5545 untuk DST
- Sifat objek: *immutable*

## Compability

| Teknologi | Versi minimal |
|---|---|
| Chrome | 144 |
| Edge | 144 |
| Firefox | 139 |
| Opera | 128 |
| Safari | 27.3 |

## Reference

- Apple. (2026, December 14). *Safari 27.3 release notes*. Apple Developer Documentation. https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes
- W3Schools. (n.d.). *JavaScript temporal intro*. https://www.w3schools.com/js/js_temporal_intro.asp
