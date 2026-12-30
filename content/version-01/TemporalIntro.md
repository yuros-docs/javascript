---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Temporal"
group: "JavaScript"
sorts: 292
terms: "programming"
owner: Nayla-Farah-Nursetyowati 
description: "Pengenalan Temporal, standar tanggal dan waktu di JavaScript, beserta contoh kode dan output."
---

## General

**Temporal** adalah standar baru untuk tanggal dan waktu di JavaScript, yang dirancang untuk menggantikan objek `Date`. Objek Temporal bersifat *immutable* (tidak dapat diubah) serta mendukung zona waktu, *daylight saving time* (DST), perhitungan tanggal, dan kalender non-Gregorian.

Temporal mencapai TC39 Stage 4 pada 11 Maret 2026 dan dijadwalkan masuk ECMAScript 2027.

## Attribute

| Tipe / Fitur | Isi | Contoh |
| --- | --- | --- |
| `Duration` | Lamanya waktu (`years` sampai `nanoseconds`) | snipet 2 |
| `Instant` | Momen pasti dalam UTC | snipet 3 |
| `PlainDateTime` | Tanggal dan jam | snipet 4 |
| `PlainDate` | Tanggal | snipet 5 |
| `PlainYearMonth` | Tahun dan bulan | snipet 6 |
| `PlainMonthDay` | Bulan dan hari | snipet 7 |
| `PlainTime` | Jam | snipet 8 |
| `ZonedDateTime` | Tanggal, jam, dan zona waktu | snipet 9 |
| `Now` | Waktu sistem saat ini | snipet 10 |

Aturan konversi (Ya = dapat diubah langsung):

| Dari \ Ke | PlainDate | PlainTime | PlainDateTime | ZonedDateTime | Instant |
| --- | --- | --- | --- | --- | --- |
| PlainDate | - | Tidak | Ya | Ya | Tidak |
| PlainTime | Tidak | - | Tidak | Tidak | Tidak |
| PlainDateTime | Ya | Ya | - | Ya | Tidak |
| ZonedDateTime | Ya | Ya | Ya | - | Ya |
| Instant | Tidak | Tidak | Tidak | Ya | - |

## Example

Dijalankan dengan Node.js v26.15.1, zona waktu sistem `Asia/Jakarta`.

###  code snipet 1

**Temporal vs Date**

Bulan pada `Date` dimulai dari 0, sedangkan Temporal dari 1. `Date` juga dapat diubah, sedangkan Temporal tidak.

```javascript
const lama = new Date(2026, 0, 15);
const baru = Temporal.PlainDate.from("2026-01-15");

console.log(lama.getMonth(), baru.month);

lama.setDate(20);
baru.add({ days: 5 });
console.log(lama.getDate(), baru.day);
```

Output:

```text
0 1
20 15
```

###  code snipet 2

**Temporal.Duration**

Menyatakan lamanya waktu, misalnya 7 hari 1 jam.

```javascript
const durasi = Temporal.Duration.from({ days: 7, hours: 1 });

console.log(durasi.days, durasi.hours);
console.log(durasi.toString());
```

Output:

```text
7 1
P7DT1H
```

###  code snipet 3

**Temporal.Instant**

Satu momen pasti dalam UTC, tanpa zona waktu dan kalender.

```javascript
const momen = Temporal.Instant.from("2026-05-17T14:30:00Z");

console.log(momen.toString());
console.log(momen.epochMilliseconds);
console.log(momen.epochNanoseconds);
```

Output:

```text
2026-05-17T14:30:00Z
1779028200000
1779028200000000000n
```

###  code snipet 4

**Temporal.PlainDateTime**

Tanggal dan jam kalender tanpa zona waktu.

```javascript
const jadwal = Temporal.PlainDateTime.from("2026-05-07T14:30:00");

console.log(jadwal.year, jadwal.month, jadwal.hour);
console.log(jadwal.toString());
```

Output:

```text
2026 5 14
2026-05-07T14:30:00
```

###  code snipet 5

**Temporal.PlainDate**

Tanggal tanpa jam, cocok untuk ulang tahun atau hari libur.

```javascript
const tanggal = Temporal.PlainDate.from("2026-05-01");

console.log(tanggal.toString());
console.log(tanggal.dayOfWeek); // 1 = Senin
```

Output:

```text
2026-05-01
5
```

###  code snipet 6

**Temporal.PlainYearMonth**

Hanya tahun dan bulan.

```javascript
const periode = Temporal.PlainYearMonth.from("2026-05");

console.log(periode.toString());
console.log(periode.daysInMonth);
```

Output:

```text
2026-05
31
```

###  code snipet 7

**Temporal.PlainMonthDay**

Hanya bulan dan hari.

```javascript
const libur = Temporal.PlainMonthDay.from("05-17");

console.log(libur.toString());
console.log(libur.toPlainDate({ year: 2026 }).toString());
```

Output:

```text
05-17
2026-05-17
```

###  code snipet 8

**Temporal.PlainTime**

Hanya jam, cocok untuk jam buka atau alarm.

```javascript
const buka = Temporal.PlainTime.from("10:30:00");

console.log(buka.toString());
console.log(buka.add({ hours: 2 }).toString());
```

Output:

```text
10:30:00
12:30:00
```

###  code snipet 9

**Temporal.ZonedDateTime**

Tanggal dan jam beserta zona waktu, sehingga konversi antarzona menjadi jelas.

```javascript
const rapat = Temporal.ZonedDateTime.from("2026-05-07T14:30[Asia/Jakarta]");

console.log(rapat.toString());
console.log(rapat.withTimeZone("Asia/Tokyo").toString());
```

Output:

```text
2026-05-07T14:30:00+07:00[Asia/Jakarta]
2026-05-07T16:30:00+09:00[Asia/Tokyo]
```

###  code snipet 10

**Temporal.Now**

Lima method untuk membaca waktu sistem. Output bergantung pada saat kode dijalankan.

```javascript
console.log(Temporal.Now.instant().toString());
console.log(Temporal.Now.plainDateISO().toString());
console.log(Temporal.Now.plainTimeISO().toString());
console.log(Temporal.Now.plainDateTimeISO().toString());
console.log(Temporal.Now.zonedDateTimeISO().toString());
```

Output:

```text
2026-12-28T10:54:43.647677979Z
2026-12-28
17:54:43.649766113
2026-12-28T17:54:43.649785889
2026-12-28T17:54:43.649802002+07:00[Asia/Jakarta]
```

###  code snipet 11

**Temporal Arithmetic**

`add()` dan `subtract()` menghasilkan objek baru tanpa mengubah aslinya.

```javascript
const awal = Temporal.PlainDate.from("2026-01-31");

console.log(awal.add({ months: 1 }).toString());
console.log(awal.subtract({ days: 31 }).toString());
console.log(awal.toString());
```

Output:

```text
2026-02-28
2025-12-31
2026-01-31
```

###  code snipet 12

**Temporal since() dan until()**

Menghitung selisih dua tanggal. Keduanya berlawanan arah.

```javascript
const a = Temporal.PlainDate.from("2026-01-01");
const b = Temporal.PlainDate.from("2026-01-11");

console.log(a.until(b).toString());
console.log(a.since(b).toString());
```

Output:

```text
P10D
-P10D
```

###  code snipet 13

**Temporal Compare**

Gunakan `equals()` atau `compare()`. Operator `<` akan melempar error, dan `===` hanya membandingkan referensi objek.

```javascript
const a = Temporal.PlainDate.from("2026-01-01");
const b = Temporal.PlainDate.from("2026-01-01");

console.log(a === b);
console.log(a.equals(b));
console.log(Temporal.PlainDate.compare(a, b));
try {
  console.log(a < b);
} catch (e) {
  console.log(e.name);
}
```

Output:

```text
false
true
0
TypeError
```

###  code snipet 14

**Temporal Conversion**

Sebuah tipe dapat diubah ke tipe lain sesuai aturan konversi.

```javascript
const tgl = Temporal.PlainDate.from("2026-05-07");
const gabung = tgl.toPlainDateTime("14:30");
const zona = gabung.toZonedDateTime("Asia/Jakarta");

console.log(gabung.toString());
console.log(gabung.toPlainTime().toString());
console.log(zona.toInstant().toString());
console.log(zona.toInstant().toZonedDateTimeISO("UTC").toString());
```

Output:

```text
2026-05-07T14:30:00
14:30:00
2026-05-07T07:30:00Z
2026-05-07T07:30:00+00:00[UTC]
```

###  code snipet 15

**Temporal Formats**

`toString()` untuk format standar, `toLocaleString()` dan `Intl.DateTimeFormat` untuk format sesuai bahasa.

```javascript
const tgl = Temporal.PlainDate.from("2026-05-07");
const format = new Intl.DateTimeFormat("id-ID", { dateStyle: "full" });

console.log(tgl.toString());
console.log(tgl.toLocaleString("en-US"));
console.log(format.format(tgl));
```

Output:

```text
2026-05-07
5/7/2026
Kamis, 07 Mei 2026
```

## Security and Privacy

- Validasi input tanggal dari pengguna. Secara default nilai berlebih pada objek disesuaikan, jadi gunakan `overflow: "reject"` jika input harus ditolak.

```javascript
try {
  Temporal.PlainDate.from(
    { year: 2026, month: 2, day: 30 },
    { overflow: "reject" }
  );
} catch (e) {
  console.log(e.name);
}
```

Output:

```text
RangeError
```

- Zona waktu pengguna dapat menjadi petunjuk lokasi. Kumpulkan dan simpan hanya bila diperlukan.
- Jangan hanya mempercayai jam perangkat pengguna untuk keputusan keamanan, misalnya masa berlaku token. Periksa di server.

## Technical Summary

- Bulan dimulai dari 1.
- Operasi menghasilkan objek baru.
- Presisi sampai nanodetik.
- Gunakan `Instant` untuk mencatat momen, `ZonedDateTime` untuk jadwal berzona, dan `Plain*` bila zona waktu tidak relevan.

## Spesifications

| Nama | Keterangan |
| --- | --- |
| ECMAScript (proposal Temporal) | Spesifikasi API Temporal, Stage 4 |
| ISO 8601 | Standar internasional format tanggal dan waktu |
| RFC 3339 | Standar format waktu di internet |
| RFC 9557 | Perluasan RFC 3339, termasuk anotasi zona waktu |

## Compability

| Lingkungan | Dukungan native | Sejak |
| --- | --- | --- |
| Firefox | Ya | 139 (Mei 2025) |
| Chrome | Ya | 144 (Januari 2026) |
| Edge | Ya | 144 (Januari 2026) |
| Opera | Ya | 128 (2026) |
| Safari (macOS dan iOS) | Ya | 27.3 (Desember 2026) |
| Node.js | Ya | 26 (Mei 2026) |

Untuk browser atau runtime lama, gunakan polyfill seperti `temporal-polyfill` atau `@js-temporal/polyfill`.

## Reference

- Apple. (2026). *Safari 27.3 release notes*. Apple Developer Documentation. https://developer.apple.com/documentation/safari-release-notes/safari-27_3-release-notes
- Ross, S. J. (2026, December 4). *JavaScript Temporal is here: Can you use it yet?* RealJS. https://realjs.com/javascript-temporal/
- TC39. (n.d.). *Finished proposals*. GitHub. Retrieved December 28, 2026, from https://github.com/tc39/proposals/blob/main/finished-proposals.md
- The Machine Herald. (2026, December). *Safari 27.3 makes Temporal baseline across major browsers, while CSS @function and if() still lack Firefox support*. https://machineherald.io/article/2026-12/22-safari-273-makes-temporal-baseline-across-major-browsers-while-css-function-and-if-still-lack-firefox-support/
- W3Schools. (n.d.). *JavaScript Temporal tutorial*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_temporal.asp
