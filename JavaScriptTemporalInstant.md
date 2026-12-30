---
date: 2026-12-29T10:00:00+07:00
title: "JavaScript Temporal Instant"
group: ""
sorts: 1
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Dokumentasi tentang Temporal.Instant pada JavaScript untuk merepresentasikan, membuat, membandingkan, dan mengonversi waktu yang tepat berdasarkan UTC."
---

## General

`Temporal.Instant` adalah objek JavaScript yang digunakan untuk mewakili satu titik waktu yang pasti berdasarkan standar **UTC (Coordinated Universal Time)**. Objek ini tidak menyimpan zona waktu atau kalender. Dengan demikian, satu nilai `Instant` menunjukkan momen yang sama meskipun dilihat dari wilayah atau zona waktu yang berbeda.

Contoh format waktu UTC adalah `2026-08-10T09:15:00Z`. Huruf `T` memisahkan bagian tanggal dan waktu, sedangkan `Z` menandakan bahwa waktu tersebut menggunakan UTC dengan selisih nol.

UTC menjadi acuan waktu global. Waktu lokal suatu wilayah diperoleh dengan menyesuaikan UTC berdasarkan zona waktunya. Misalnya, Jakarta menggunakan UTC+7, sedangkan Tokyo menggunakan UTC+9. Penyesuaian zona waktu tidak mengubah momen yang direpresentasikan oleh sebuah `Temporal.Instant`.

Waktu pada `Temporal.Instant` dihitung sebagai jumlah nanodetik sejak **Unix epoch**, yaitu 1 Januari 1970 pukul 00.00.00 UTC. Karena itu, objek ini cocok untuk menyimpan timestamp, mencatat aktivitas server, membuat log, dan membandingkan waktu kejadian.

## Attribute

| Atribut / Metode | Kegunaan |
|---|---|
| `Temporal.Instant` | Objek untuk merepresentasikan momen yang tepat dalam UTC. |
| `new Temporal.Instant()` | Membuat objek dari nilai nanodetik bertipe `BigInt`. |
| `Temporal.Instant.from()` | Membuat objek dari string tanggal-waktu berformat yang sesuai. |
| `fromEpochMilliseconds()` | Membuat objek dari jumlah milidetik sejak Unix epoch. |
| `fromEpochNanoseconds()` | Membuat objek dari jumlah nanodetik sejak Unix epoch. |
| `Temporal.Now.instant()` | Mengambil waktu saat ini sebagai objek `Instant`. |
| `epochMilliseconds` | Mengambil timestamp dalam satuan milidetik. |
| `epochNanoseconds` | Mengambil timestamp dalam satuan nanodetik. |
| `compare()` | Membandingkan dua objek dan menghasilkan `-1`, `0`, atau `1`. |
| `equals()` | Memeriksa apakah dua objek menunjukkan momen yang sama. |
| `add()` dan `subtract()` | Menambahkan atau mengurangi durasi dari suatu momen. |
| `toZonedDateTimeISO()` | Mengubah `Instant` menjadi waktu pada zona waktu tertentu. |
| `toString()` | Menghasilkan representasi teks dari waktu tersebut. |
| `toJSON()` | Menghasilkan format teks yang dapat digunakan dalam serialisasi JSON. |

## Example

Contoh berikut menggunakan skenario yang berbeda dari contoh pada sumber. Setiap potongan kode dibuat sederhana agar mudah dipahami. Contoh memerlukan lingkungan JavaScript yang mendukung Temporal.

### code snipet 1

**Mencatat waktu pendaftaran acara dari teks UTC**

```javascript
const waktuAcara = Temporal.Instant.from("2026-09-12T03:00:00Z");

console.log(waktuAcara.toString());
```

Kode tersebut membuat objek `Instant` dari waktu pendaftaran acara. Nilai `Z` menunjukkan bahwa waktu ditulis dalam UTC.

### code snipet 2

**Mengambil waktu saat ini dan membaca timestamp**

```javascript
const waktuSekarang = Temporal.Now.instant();

console.log("Waktu:", waktuSekarang.toString());
console.log("Timestamp (ms):", waktuSekarang.epochMilliseconds);
```

`Temporal.Now.instant()` mengambil momen saat kode dijalankan. Properti `epochMilliseconds` memberikan nilai waktu dalam milidetik sejak Unix epoch.

### code snipet 3

**Membandingkan waktu mulai dan waktu selesai**

```javascript
const mulai = Temporal.Instant.from("2026-10-01T08:00:00Z");
const selesai = Temporal.Instant.from("2026-10-01T09:30:00Z");

const hasil = Temporal.Instant.compare(mulai, selesai);

if (hasil < 0) {
  console.log("Waktu mulai lebih awal.");
}
```

Metode `compare()` membandingkan dua momen. Hasil negatif berarti nilai pertama lebih awal, nol berarti keduanya sama, dan hasil positif berarti nilai pertama lebih akhir.

### code snipet 4

**Mengubah waktu UTC ke zona waktu Jakarta**

```javascript
const waktuServer = Temporal.Instant.from("2026-11-20T02:00:00Z");

const waktuJakarta = waktuServer.toZonedDateTimeISO("Asia/Jakarta");

console.log(waktuJakarta.toString());
```

Objek `Instant` tidak menyimpan zona waktu. Untuk menampilkan waktu berdasarkan wilayah tertentu, gunakan `toZonedDateTimeISO()` dengan nama zona waktu yang sesuai.

### code snipet 5

**Menambahkan durasi pada waktu pengiriman**

```javascript
const waktuKirim = Temporal.Instant.from("2026-12-05T04:00:00Z");

const perkiraanTiba = waktuKirim.add({ hours: 6 });

console.log("Waktu tiba:", perkiraanTiba.toString());
```

Metode `add()` menghasilkan objek `Instant` baru setelah durasi ditambahkan. Pada contoh ini, perkiraan waktu tiba dihitung enam jam setelah waktu pengiriman.

## Security and Privacy

`Temporal.Instant` membantu pencatatan waktu secara konsisten, tetapi tidak menyediakan perlindungan keamanan atau privasi dengan sendirinya. Beberapa hal yang perlu diperhatikan:

- Hindari memasukkan informasi pribadi ke dalam timestamp atau catatan log jika informasi tersebut tidak diperlukan.
- Pastikan data waktu yang diterima dari pengguna atau layanan lain divalidasi sebelum digunakan.
- Gunakan koneksi yang aman ketika mengirim timestamp melalui jaringan.
- Jangan menganggap timestamp sebagai bukti identitas atau bukti bahwa suatu aktivitas benar-benar dilakukan oleh pihak tertentu. Untuk kebutuhan tersebut, diperlukan mekanisme autentikasi dan pencatatan yang dapat dipercaya.
- Perhatikan sinkronisasi jam pada sistem yang menghasilkan timestamp agar catatan waktu tidak membingungkan.

## Technical Summary

`Temporal.Instant` merupakan bagian dari API Temporal pada JavaScript. Tipe ini berfokus pada representasi satu momen absolut dalam garis waktu UTC, bukan pada tampilan tanggal dan jam lokal.

Pembuatan objek dapat dilakukan melalui string, nilai epoch milidetik, nilai epoch nanodetik, konstruktor dengan `BigInt`, atau waktu saat ini melalui `Temporal.Now.instant()`. Nilai epoch internal menggunakan presisi nanodetik. Untuk kebutuhan integrasi, nilai tersebut dapat dibaca melalui `epochMilliseconds` atau `epochNanoseconds`.

Objek `Instant` dapat dibandingkan menggunakan `compare()` atau `equals()`, serta dapat dimodifikasi secara tidak langsung dengan `add()` dan `subtract()` yang menghasilkan objek baru. Untuk menampilkan waktu sesuai zona tertentu, konversikan ke `Temporal.ZonedDateTime` menggunakan `toZonedDateTimeISO()`.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Teknologi | JavaScript Temporal API |
| Objek utama | `Temporal.Instant` |
| Standar waktu | UTC (Coordinated Universal Time) |
| Titik awal timestamp | Unix epoch: 1 Januari 1970, 00.00.00 UTC |
| Satuan presisi internal | Nanodetik |
| Format teks | Format tanggal-waktu standar seperti ISO 8601 / RFC 9557 |
| Pembuatan objek | Konstruktor, string, epoch milidetik, epoch nanodetik, dan waktu saat ini |
| Kegunaan | Timestamp, log, pencatatan peristiwa, dan perbandingan momen |
| Konversi zona waktu | Menggunakan `toZonedDateTimeISO()` |

## Compability

| Teknologi / Lingkungan | Kompatibilitas dan keterangan |
|---|---|
| JavaScript modern | Dapat digunakan pada lingkungan yang telah menyediakan Temporal API. |
| Browser web | Dukungan bergantung pada browser dan versinya; periksa kompatibilitas sebelum digunakan pada aplikasi produksi. |
| Node.js | Dukungan bergantung pada versi runtime yang digunakan. |
| TypeScript | Dapat digunakan jika lingkungan dan definisi tipe yang dipakai menyediakan API Temporal. |
| Sistem backend dan database | Timestamp UTC dapat dipertukarkan sebagai teks atau angka epoch, selama format dan satuannya disepakati. |
| JavaScript tanpa dukungan Temporal | Diperlukan polyfill atau pendekatan alternatif apabila runtime belum menyediakan API ini. |

## Reference

- https://www.w3schools.com/js/js_temporal_instant.asp
