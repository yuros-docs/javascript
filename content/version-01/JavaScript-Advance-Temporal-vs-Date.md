---
date: 2026-12-27T09:00:00+07:00
title: "JavaScript Temporal vs Date"
group: "JavaScript"
sorts: 304
terms: "programing"
owner: Ghina Tsawab
description: "A comparison of JavaScript Temporal and Date, covering month numbering, immutability, parsing, time zones, DST, date differences, and precision."
---

## General

`Temporal` adalah cara modern di JavaScript untuk mengolah tanggal dan waktu. Ia dirancang untuk memperbaiki kelemahan objek `Date` yang lama (W3Schools, n.d.-a).

`Date` cukup untuk catatan waktu sederhana atau lingkungan lama yang belum mendukung Temporal. `Temporal` lebih baik untuk zona waktu, pengguna internasional, dan perhitungan tanggal (W3Schools, n.d.-b).

## Attribute

### Perbandingan

Sumber tabel: W3Schools (n.d.-b).

| Hal | `Date` | `Temporal` |
|---|---|---|
| Nomor bulan | Mulai dari 0 (Januari = 0) | Mulai dari 1 (Januari = 1) |
| Perubahan nilai | Objek asli bisa berubah (*mutable*) | Tidak berubah (*immutable*), hasilnya objek baru |
| Membaca teks tanggal | Format berbeda bisa ditafsirkan berbeda | Ketat memakai format standar |
| Zona waktu | Terbatas pada waktu lokal dan UTC | Mendukung zona waktu bernama |
| Pergantian jam musim panas (DST) | Rawan salah hitung | Aman jika memakai `ZonedDateTime` |
| Selisih tanggal | Hasil milidetik, dihitung manual | Ada method seperti `until()` |
| Ketelitian | Milidetik | Nanodetik |

### Jenis Objek Temporal

Sumber tabel: W3Schools (n.d.-a). `Now` bukan jenis nilai, melainkan kumpulan method untuk mengambil waktu sekarang.

| Objek | Isi |
|---|---|
| `PlainDate` | Tanggal |
| `PlainTime` | Jam |
| `PlainDateTime` | Tanggal dan jam |
| `PlainYearMonth` | Tahun dan bulan |
| `PlainMonthDay` | Bulan dan hari |
| `ZonedDateTime` | Tanggal dan jam dengan zona waktu |
| `Instant` | Satu titik waktu |
| `Duration` | Lama waktu |
| `Now` | Waktu sekarang |

## Example

Setiap `code snipet` memuat satu contoh dari tiap topik (A sampai H). Tiap contoh dibungkus `{ }` agar nama variabel tidak bentrok.

Jika muncul `Temporal is not defined`, pasang polyfill dengan `npm i @js-temporal/polyfill`, lalu tambahkan baris berikut di awal kode:

```javascript
const { Temporal } = require("@js-temporal/polyfill");
```

Baris `require` ini untuk Node.js (CommonJS, file `.js`). Pada file `.mjs`, gunakan `import { Temporal } from "@js-temporal/polyfill";`.

###  code snipet 1

```javascript
// A. Nomor bulan: Tahun baru
{
  let d = new Date(2026, 0, 1);
  let t = new Temporal.PlainDate(2026, 1, 1);
  console.log(d.getMonth(), t.month);
}

// B. Berubah atau tetap: Date ikut berubah
{
  let a = new Date(2026, 0, 1);
  a.setDate(10);
  console.log(a.getDate());
}

// C. Membaca teks: Format ISO
{
  console.log(Temporal.PlainDate.from("2026-05-17").day);
}

// D. Zona waktu: Jakarta
{
  console.log(Temporal.Instant.from("2026-01-01T00:00Z").toZonedDateTimeISO("Asia/Jakarta").hour);
}

// E. DST di Oslo: Tambah 1 hari (jam tetap)
{
  let a = Temporal.ZonedDateTime.from("2026-03-29T00:00[Europe/Oslo]");
  let b = a.add({ days: 1 });
  console.log(b.toPlainDateTime().toString());
}

// F. Selisih: Selisih hari dengan Date
{
  let a = new Date("2026-01-01");
  let b = new Date("2026-01-11");
  console.log((b - a) / 86400000);
}

// G. Ketelitian: Date: milidetik
{
  console.log(new Date("2026-01-01T00:00:00.123456Z").getUTCMilliseconds());
}

// H. Jenis objek: PlainTime
{
  console.log(Temporal.PlainTime.from("07:30").toString());
}
```

Output:

```
0 1
10
17
7
2026-03-30T00:00:00
10
123
07:30:00
```

###  code snipet 2

```javascript
// A. Nomor bulan: Hari Kemerdekaan
{
  let t = new Temporal.PlainDate(2026, 8, 17);
  console.log(t.toString());
}

// B. Berubah atau tetap: Dua variabel, satu objek
{
  let a = new Date(2026, 0, 1);
  let b = a;
  b.setDate(20);
  console.log(a.getDate());
}

// C. Membaca teks: Tanggal dan jam
{
  console.log(Temporal.PlainDateTime.from("2026-05-17T08:30").hour);
}

// D. Zona waktu: Makassar
{
  console.log(Temporal.Instant.from("2026-01-01T00:00Z").toZonedDateTimeISO("Asia/Makassar").hour);
}

// E. DST di Oslo: Tambah 24 jam (jam bergeser)
{
  let a = Temporal.ZonedDateTime.from("2026-03-29T00:00[Europe/Oslo]");
  let b = a.add({ hours: 24 });
  console.log(b.toPlainDateTime().toString());
}

// F. Selisih: Selisih hari dengan until()
{
  let a = Temporal.PlainDate.from("2026-01-01");
  console.log(a.until("2026-01-11").days);
}

// G. Ketelitian: Milidetik
{
  console.log(Temporal.PlainTime.from("10:00:00.123456789").millisecond);
}

// H. Jenis objek: PlainYearMonth
{
  console.log(Temporal.PlainYearMonth.from("2026-02").daysInMonth);
}
```

Output:

```
2026-08-17
20
8
8
2026-03-30T01:00:00
10
123
28
```

###  code snipet 3

```javascript
// A. Nomor bulan: Bulan Mei pada Date
{
  let d = new Date(2026, 4, 17);
  console.log(d.getMonth() + 1);
}

// B. Berubah atau tetap: Menambah hari
{
  let a = Temporal.PlainDate.from("2026-01-01");
  let b = a.add({ days: 7 });
  console.log(a.toString(), b.toString());
}

// C. Membaca teks: Format salah ditolak
{
  try {
    Temporal.PlainDate.from("17/05/2026");
  } catch (e) {
    console.log("Format ditolak");
  }
}

// D. Zona waktu: Jayapura
{
  console.log(Temporal.Instant.from("2026-01-01T00:00Z").toZonedDateTimeISO("Asia/Jayapura").hour);
}

// E. DST di Oslo: Lompatan jam 2 ke jam 3
{
  let a = Temporal.ZonedDateTime.from("2026-03-29T01:00[Europe/Oslo]");
  let b = a.add({ hours: 1 });
  console.log(b.toPlainDateTime().toString());
}

// F. Selisih: Menuju tahun baru
{
  let a = Temporal.PlainDate.from("2026-12-27");
  console.log(a.until("2027-01-01").days);
}

// G. Ketelitian: Mikrodetik
{
  console.log(Temporal.PlainTime.from("10:00:00.123456789").microsecond);
}

// H. Jenis objek: PlainMonthDay
{
  console.log(Temporal.PlainMonthDay.from("08-17").toString());
}
```

Output:

```
5
2026-01-01 2026-01-08
Format ditolak
9
2026-03-29T03:00:00
5
456
08-17
```

###  code snipet 4

```javascript
// A. Nomor bulan: Membaca bulan
{
  console.log(Temporal.PlainDate.from("2026-12-25").month);
}

// B. Berubah atau tetap: Mengurangi hari
{
  let a = Temporal.PlainDate.from("2026-01-10");
  console.log(a.subtract({ days: 3 }).toString());
}

// C. Membaca teks: Tanggal tidak ada
{
  try {
    Temporal.PlainDate.from("2026-02-30");
  } catch (e) {
    console.log("Tanggal tidak valid");
  }
}

// D. Zona waktu: Jam di Tokyo
{
  let jkt = Temporal.ZonedDateTime.from("2026-01-01T10:00[Asia/Jakarta]");
  console.log(jkt.withTimeZone("Asia/Tokyo").hour);
}

// E. DST di Oslo: Akhir DST, tambah 1 hari
{
  let a = Temporal.ZonedDateTime.from("2026-10-25T00:00[Europe/Oslo]");
  let b = a.add({ days: 1 });
  console.log(b.toPlainDateTime().toString());
}

// F. Selisih: Selisih bulan
{
  let a = Temporal.PlainDate.from("2026-01-01");
  console.log(a.until("2026-06-01", { largestUnit: "month" }).months);
}

// G. Ketelitian: Nanodetik
{
  console.log(Temporal.PlainTime.from("10:00:00.123456789").nanosecond);
}

// H. Jenis objek: Duration
{
  console.log(Temporal.Duration.from({ hours: 1, minutes: 30 }).total("minutes"));
}
```

Output:

```
12
2026-01-07
Tanggal tidak valid
12
2026-10-26T00:00:00
5
789
90
```

###  code snipet 5

```javascript
// A. Nomor bulan: Bulan 12 pada Date meluap
{
  let d = new Date(2026, 12, 1);
  console.log(d.getFullYear(), d.getMonth());
}

// B. Berubah atau tetap: Mengganti tahun
{
  let a = Temporal.PlainDate.from("2026-05-17");
  let b = a.with({ year: 2027 });
  console.log(a.year, b.year);
}

// C. Membaca teks: Date dengan teks ngawur
{
  console.log(new Date("halo").getTime());
}

// D. Zona waktu: Date ditampilkan dalam UTC
{
  let d = new Date("2026-05-01T07:00:00+07:00");
  console.log(d.toISOString());
}

// E. DST di Oslo: Akhir DST, tambah 24 jam
{
  let a = Temporal.ZonedDateTime.from("2026-10-25T00:00[Europe/Oslo]");
  let b = a.add({ hours: 24 });
  console.log(b.toPlainDateTime().toString());
}

// F. Selisih: Lama kuliah
{
  let a = Temporal.PlainTime.from("08:00");
  console.log(a.until("09:40").toString());
}

// G. Ketelitian: Menambah 1 nanodetik
{
  console.log(Temporal.PlainTime.from("10:00").add({ nanoseconds: 1 }).toString());
}

// H. Jenis objek: Now
{
  console.log(Temporal.Now.plainDateISO().toString());
}
```

Output:

```
2027 0
2026 2027
NaN
2026-05-01T00:00:00.000Z
2026-10-25T23:00:00
PT1H40M
10:00:00.000000001
2026-12-27
```

Catatan: output terakhir pada `code snipet 5` mengikuti tanggal saat kode dijalankan.

## Security and Privacy

Bagian ini berisi saran praktik dari penulis dan tidak diambil dari daftar referensi.

- **Validasi input tanggal.** Bungkus `from()` dengan `try...catch` karena teks yang tidak valid menghasilkan error.
- **Waktu dari klien.** Jam perangkat dapat diubah pengguna. Masa berlaku token, promo, atau tenggat harus diperiksa di server.
- **Zona waktu sebagai data pribadi.** Zona waktu dapat menunjukkan perkiraan lokasi pengguna. Kumpulkan hanya jika diperlukan.
- **Data sensitif.** Lindungi tanggal lahir dan jangan mencetaknya ke log produksi.

## Technical Summary

- Objek Temporal bersifat *immutable*. `add()`, `subtract()`, dan `with()` menghasilkan objek baru (W3Schools, n.d.-b).
- Saran penulis: simpan titik waktu sebagai `Instant` atau teks UTC, lalu ubah ke zona waktu pengguna saat ditampilkan.
- Pada `ZonedDateTime`, menambah 1 hari dan menambah 24 jam dapat menghasilkan jam berbeda saat pergantian DST (lihat contoh E).
- `Date` menyimpan waktu sebagai jumlah milidetik sejak 1 Januari 1970 UTC (Ecma International, 2026).

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript (ECMAScript) |
| Status Temporal | TC39 Stage 4 (Maret 2026), dijadwalkan masuk ECMAScript 2027 (Ecma TC39, n.d.); belum termasuk ECMAScript 2026 |
| Status Date | Bagian dari standar ECMA-262 |
| Format teks | ISO 8601 / RFC 3339; `Temporal` juga mendukung RFC 9557 (W3Schools, n.d.-b) |
| Ekstensi file | `.js`, `.mjs` |

## Compability

| Teknologi | `Date` | `Temporal` | Catatan |
|---|---|---|---|
| Chrome dan Edge | Ya | Ya | Temporal sejak versi 144 (W3Schools, n.d.-a) |
| Firefox | Ya | Ya | Temporal sejak versi 139 (W3Schools, n.d.-a) |
| Safari | Ya | Ya | Temporal sejak versi 27.3, 14 Desember 2026 (Apple, 2026) |
| Node.js | Ya | Ya | Temporal aktif bawaan sejak versi 26 (Node.js, 2026) |
| Browser atau Node.js versi lama | Ya | Tidak | Gunakan `@js-temporal/polyfill` (W3Schools, n.d.-a) |

## Reference

- Apple. (2026, December 14). *Safari 27.3 release notes*. Apple Developer Documentation. https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes
- Ecma International. (2026). *ECMAScript 2026 language specification* (ECMA-262, 17th ed.). https://tc39.es/ecma262/2026/
- Ecma TC39. (n.d.). *Finished proposals*. GitHub. https://github.com/tc39/proposals/blob/main/finished-proposals.md
- Node.js. (2026, May 5). *Node.js 26.0.0 (Current)*. https://nodejs.org/en/blog/release/v26.0.0
- W3Schools. (n.d.-a). *JavaScript Temporal*. https://www.w3schools.com/js/js_temporal.asp
- W3Schools. (n.d.-b). *JavaScript Temporal vs Date*. https://www.w3schools.com/js/js_temporal_vs_date.asp
