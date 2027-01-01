---
date: 2026-12-28T00:27:00+07:00
title: "JavaScript Temporal Conversion"
group: "JavaScript"
sorts: 288
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide to converting between Temporal types in JavaScript, covering time zone conversion, Legacy Date to Instant, PlainDate, PlainDateTime, ZonedDateTime, and special Temporal types."
---

## General

Di dalam JavaScript modern, API **Temporal** menyediakan berbagai tipe objek tanggal dan waktu seperti `PlainDate`, `PlainTime`, `PlainDateTime`, `ZonedDateTime`, `Instant`, `PlainYearMonth`, dan `PlainMonthDay`. Halaman ini membahas aturan dan metode konversi untuk mengubah satu tipe Temporal ke tipe Temporal lainnya, termasuk konversi dari objek `Date` lama (*legacy*) ke `Temporal.Instant` serta konversi antar zona waktu.

## Attribute

Berikut adalah aturan dan metode utama dalam konversi Temporal di JavaScript:

1. **Legacy `Date` ke `Temporal.Instant`**
   Untuk mengubah objek `Date` lama ke `Temporal.Instant`, gunakan metode `toTemporalInstant()` (contoh: `const instant = legacyDate.toTemporalInstant();`).

2. **Menggabungkan dan Memisahkan Tanggal & Waktu**
   - **`PlainDate` ke `PlainDateTime`**: Gunakan `date.toPlainDateTime()` (atau sertakan waktu seperti `date.toPlainDateTime("14:30")`). Anda juga bisa menggabungkan objek `PlainDate` dan `PlainTime` dengan `date.toPlainDateTime(time)`.
   - **`PlainDateTime` ke `PlainDate` / `PlainTime`**: Gunakan `datetime.toPlainDate()` untuk mengambil tanggalnya saja atau `datetime.toPlainTime()` untuk mengambil waktunya saja.

3. **Konversi dengan `ZonedDateTime`**
   - **`PlainDateTime` ke `ZonedDateTime`**: Karena `PlainDateTime` tidak menyimpan informasi zona waktu, Anda **wajib** menyertakan zona waktu saat memanggil `toZonedDateTime("Europe/Oslo")`. Memanggilnya tanpa argumen adalah salah.
   - **`ZonedDateTime` ke Tipe Lain**: Anda dapat langsung mengonversi `ZonedDateTime` menggunakan `toPlainDateTime()`, `toPlainDate()`, `toPlainTime()`, atau `toInstant()`.

4. **Konversi `Instant` ke `ZonedDateTime`**
   Objek `Instant` **tidak memiliki** metode `toZonedDateTime()`. Anda wajib menggunakan `toZonedDateTimeISO("Europe/Oslo")` dengan menyertakan zona waktu.

5. **Special Temporal Types (`PlainYearMonth` & `PlainMonthDay`)**
   Kedua tipe ini memerlukan bagian tanggal yang kurang sebelum dapat menjadi tanggal penuh (`PlainDate`):
   - `PlainYearMonth` ke `PlainDate`: wajib menyertakan nilai `day` (contoh: `yearMonth.toPlainDate({ day: 17 })`).
   - `PlainMonthDay` ke `PlainDate`: wajib menyertakan nilai `year` (contoh: `monthDay.toPlainDate({ year: 2026 })`).
   - Keduanya tidak dapat dikonversi langsung ke `toPlainDateTime()` maupun `toZonedDateTime()`.

6. **Time Zone Conversion (`withTimeZone()`)**
   Untuk mengonversi waktu dari satu zona waktu ke zona waktu lain pada objek `ZonedDateTime`, gunakan metode `withTimeZone()`.

## Example

Berikut adalah 5 contoh kode JavaScript yang mendemonstrasikan konversi tipe Temporal beserta output-nya:

### code snipet 1

Mengonversi objek `Date` lama (*legacy*) ke `Temporal.Instant`:

```javascript
const legacyDate = new Date("2026-05-17T12:00:00Z");
const instant = legacyDate.toTemporalInstant();

console.log(instant.toString());
```

**Output:**
```text
2026-05-17T12:00:00Z
```

### code snipet 2

Menggabungkan `PlainDate` dan `PlainTime` menjadi `PlainDateTime`:

```javascript
const date = Temporal.PlainDate.from("2026-05-17");
const time = Temporal.PlainTime.from("14:30");

const dateTime = date.toPlainDateTime(time);
console.log(dateTime.toString());
```

**Output:**
```text
2026-05-17T14:30:00
```

### code snipet 3

Mengonversi `PlainDateTime` ke `ZonedDateTime` dengan zona waktu yang wajib disertakan:

```javascript
const dateTime = Temporal.PlainDateTime.from("2026-05-17T14:30");
const zoned = dateTime.toZonedDateTime("Europe/Oslo");

console.log(zoned.toString());
```

**Output:**
```text
2026-05-17T14:30:00+02:00[Europe/Oslo]
```

### code snipet 4

Mengonversi `Instant` ke `ZonedDateTime` menggunakan `toZonedDateTimeISO()` dan tipe khusus ke `PlainDate`:

```javascript
const instant = Temporal.Instant.from("2026-05-17T12:00:00Z");
const zoned = instant.toZonedDateTimeISO("Europe/Oslo");

const yearMonth = new Temporal.PlainYearMonth(2026, 5);
const fullDateFromYM = yearMonth.toPlainDate({ day: 17 });

console.log(zoned.toString());
console.log(fullDateFromYM.toString());
```

**Output:**
```text
2026-05-17T14:00:00+02:00[Europe/Oslo]
2026-05-17
```

### code snipet 5

Mengonversi zona waktu pada `ZonedDateTime` menggunakan `withTimeZone()`:

```javascript
const zdtOslo = Temporal.ZonedDateTime.from("2026-05-17T14:00:00+02:00[Europe/Oslo]");
const zdtTokyo = zdtOslo.withTimeZone("Asia/Tokyo");

console.log(zdtOslo.toString());
console.log(zdtTokyo.toString());
```

**Output:**
```text
2026-05-17T14:00:00+02:00[Europe/Oslo]
2026-05-17T21:00:00+09:00[Asia/Tokyo]
```

## Security and Privacy

Konversi waktu yang eksplisit dengan menyertakan informasi zona waktu (misalnya `toZonedDateTime("Europe/Oslo")` atau `toZonedDateTimeISO("Europe/Oslo")`) membantu mencegah kesalahan logika penjadwalan lintas wilayah akibat asumsi zona waktu lokal yang berbeda-beda antar perangkat pengguna atau server.

## Technical Summary

API Temporal memisahkan secara tegas objek tanggal/waktu tanpa zona waktu (`Plain*`), objek waktu absolut UTC (`Instant`), dan objek tanggal/waktu dengan zona waktu (`ZonedDateTime`). Setiap konversi yang menambahkan informasi yang sebelumnya tidak ada (seperti zona waktu, hari, atau tahun) harus diberikan secara eksplisit melalui argumen metode.

## Spesifications

| Dari (`From`) | Ke (`To`) | Metode |
| :--- | :--- | :--- |
| `Date` (Legacy) | `Instant` | `date.toTemporalInstant()` |
| `PlainDate` | `PlainDateTime` | `date.toPlainDateTime()` |
| `PlainDate` | `ZonedDateTime` | `date.toZonedDateTime()` |
| `PlainYearMonth` | `PlainDate` | `yearmonth.toPlainDate({ day })` |
| `PlainMonthDay` | `PlainDate` | `monthday.toPlainDate({ year })` |
| `PlainDateTime` | `PlainDate` | `datetime.toPlainDate()` |
| `PlainDateTime` | `PlainTime` | `datetime.toPlainTime()` |
| `PlainDateTime` | `ZonedDateTime` | `datetime.toZonedDateTime(timeZone)` |
| `ZonedDateTime` | `PlainDate` | `zoned.toPlainDate()` |
| `ZonedDateTime` | `PlainDateTime` | `zoned.toPlainDateTime()` |
| `ZonedDateTime` | `PlainTime` | `zoned.toPlainTime()` |
| `ZonedDateTime` | `Instant` | `zoned.toInstant()` |
| `Instant` | `ZonedDateTime` | `instant.toZonedDateTimeISO(timeZone)` |

## Compability

| Dari \ Ke | `PlainDate` | `PlainTime` | `PlainDateTime` | `ZonedDateTime` | `Instant` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `PlainDate` | — | No | Yes | Yes | No |
| `PlainTime` | No | — | No | No | No |
| `PlainDateTime` | Yes | Yes | — | Yes | No |
| `ZonedDateTime` | Yes | Yes | Yes | — | Yes |
| `Instant` | No | No | No | Yes | — |

## Reference

- W3Schools. (n.d.). *JavaScript Temporal Conversion*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_temporal_conversion.asp
