---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Temporal.ZonedDateTime"
group: "JavaScript"
sorts: 306
terms: "programing"
owner: Nayla Farah Nursetyowati 
description: "Menangani tanggal, waktu, dan zona waktu dengan Temporal.ZonedDateTime."
---

## General

**`Temporal.ZonedDateTime`** merepresentasikan tanggal dan waktu beserta zona waktunya, dengan memperhitungkan kalender. Tipe ini cocok untuk perhitungan internasional karena mencegah bug *daylight saving time* (DST) dan membuat konversi zona waktu lebih jelas.

Gunakan pada aplikasi internasional, sistem pemesanan, sistem penerbangan atau perjalanan, dan sistem lain yang bergantung pada zona waktu.

## Attribute

| Kelompok | Isi | Contoh |
| --- | --- | --- |
| Membuat | `new`, `from()`, `Now.zonedDateTimeISO()` | snipet 1-3, 9 |
| Konversi | `withTimeZone()`, `toInstant()`, `toPlain*()` | snipet 4, 5, 10 |
| Pembaruan | `with()`, `withPlainTime()`, `withCalendar()`, `startOfDay()`, `getTimeZoneTransition()` | snipet 8, 11 |
| Aritmetika | `add()`, `subtract()`, `round()` | snipet 6, 12 |
| Perbandingan | `compare()`, `equals()`, `since()`, `until()` | snipet 7, 13 |
| Format | `toString()`, `toJSON()`, `toLocaleString()`, `valueOf()` | snipet 14 |
| Properties | `year`, `offset`, `timeZoneId`, dan lainnya | snipet 15 |

| Tipe | Arti |
| --- | --- |
| `Instant` | Momen pasti dalam UTC |
| `PlainDateTime` | Tanggal dan jam tanpa zona waktu |
| `ZonedDateTime` | Tanggal dan jam lokal beserta zona waktu |

Method `since()` dan `until()` juga dimiliki `PlainDate`, `PlainTime`, `PlainYearMonth`, `PlainDateTime`, dan `Instant`, tetapi tidak dimiliki `PlainMonthDay`.

## Example

Dijalankan dengan Node.js v26.15.1, zona waktu sistem `Asia/Jakarta`.

###  code snipet 1

**Membuat dari objek**

Isi zona waktu (`timeZone`) bersama komponen tanggal dan jam.

```javascript
const zdt = Temporal.ZonedDateTime.from({
  timeZone: "Europe/Oslo",
  year: 2026, month: 5, day: 17,
  hour: 14, minute: 30, nanosecond: 500
});

console.log(zdt.toString());
```

Output:

```text
2026-05-17T14:30:00.0000005+02:00[Europe/Oslo]
```

###  code snipet 2

**Membuat dari string dan constructor**

Nama zona waktu ditulis dalam kurung siku. Constructor `new` menerima nanodetik epoch (BigInt) dan zona waktu.

```javascript
const a = Temporal.ZonedDateTime.from("2026-02-17T14:30:00[Europe/Oslo]");
const b = new Temporal.ZonedDateTime(0n, "Europe/Oslo");

console.log(a.toString());
console.log(b.toString());
```

Output:

```text
2026-02-17T14:30:00+01:00[Europe/Oslo]
1970-01-01T01:00:00+01:00[Europe/Oslo]
```

###  code snipet 3

**Waktu saat ini**

`Temporal.Now.zonedDateTimeISO()` mengambil tanggal, jam, dan zona waktu sistem. Output berubah setiap dijalankan.

```javascript
const now = Temporal.Now.zonedDateTimeISO();

console.log(now.toString());
```

Output:

```text
2026-12-28T17:59:51.044812012+07:00[Asia/Jakarta]
```

###  code snipet 4

**Format RFC 9557**

String terdiri dari tanggal, jam, offset UTC, dan nama zona waktu IANA.

```javascript
const zdt = Temporal.ZonedDateTime.from("2026-03-02T10:36:00[Europe/Oslo]");

console.log(zdt.toPlainDate().toString());
console.log(zdt.toPlainTime().toString());
console.log(zdt.offset);
console.log(zdt.timeZoneId);
console.log(zdt.toString());
```

Output:

```text
2026-03-02
10:36:00
+01:00
Europe/Oslo
2026-03-02T10:36:00+01:00[Europe/Oslo]
```

###  code snipet 5

**Konversi antarzona waktu**

`withTimeZone()` mengubah jam lokal, tetapi momennya tetap sama.

```javascript
const oslo = Temporal.ZonedDateTime.from("2026-05-17T14:30:00+02:00[Europe/Oslo]");
const newYork = oslo.withTimeZone("America/New_York");

console.log(newYork.toString());
console.log(oslo.toInstant().equals(newYork.toInstant()));
```

Output:

```text
2026-05-17T08:30:00-04:00[America/New_York]
true
```

###  code snipet 6

**Penambahan waktu yang aman terhadap DST**

Pada 29 Maret 2026 Oslo memajukan jam, sehingga hari itu hanya 23 jam.

```javascript
const start = Temporal.ZonedDateTime.from("2026-03-29T00:00:00+01:00[Europe/Oslo]");
const nextDay = start.add({ days: 1 });

console.log(nextDay.toString());
console.log(start.hoursInDay);
console.log(start.add({ hours: 24 }).toString());
```

Output:

```text
2026-03-30T00:00:00+02:00[Europe/Oslo]
23
2026-03-30T01:00:00+02:00[Europe/Oslo]
```

###  code snipet 7

**since() dan until()**

Menghitung durasi di antara dua waktu.

```javascript
const start = Temporal.ZonedDateTime.from("2026-02-17T09:00:00+01:00[Europe/Oslo]");
const end = Temporal.ZonedDateTime.from("2026-02-17T17:30:00+01:00[Europe/Oslo]");

console.log(end.since(start).toString());
console.log(start.until(end).toString());
```

Output:

```text
PT8H30M
PT8H30M
```

###  code snipet 8

**with()**

Membuat objek baru dengan sebagian nilai diganti.

```javascript
const zdt = Temporal.ZonedDateTime.from("2026-05-17T14:30:00[Europe/Oslo]");

const natal = zdt.with({ month: 12, day: 25 });

console.log(natal.toString());
console.log(zdt.toString());
```

Output:

```text
2026-12-25T14:30:00+01:00[Europe/Oslo]
2026-05-17T14:30:00+02:00[Europe/Oslo]
```

###  code snipet 9

**Konversi dari Instant**

`Instant` adalah momen UTC yang dapat dilihat dari zona waktu tertentu.

```javascript
const instant = Temporal.Instant.from("2026-05-17T12:30:00Z");

console.log(instant.toZonedDateTimeISO("Europe/Oslo").toString());
```

Output:

```text
2026-05-17T14:30:00+02:00[Europe/Oslo]
```

###  code snipet 10

**Instant, PlainDateTime, dan ZonedDateTime**

Perbandingan ketiga tipe dari satu nilai.

```javascript
const zdt = Temporal.ZonedDateTime.from("2026-05-17T14:30:00[Europe/Oslo]");

console.log(zdt.toInstant().toString());
console.log(zdt.toPlainDateTime().toString());
console.log(zdt.toString());
```

Output:

```text
2026-05-17T12:30:00Z
2026-05-17T14:30:00
2026-05-17T14:30:00+02:00[Europe/Oslo]
```

###  code snipet 11

**Method pembaruan lain**

`withPlainTime()`, `withCalendar()`, `startOfDay()`, dan `getTimeZoneTransition()`.

```javascript
const zdt = Temporal.ZonedDateTime.from("2026-05-17T14:30:00[Europe/Oslo]");

console.log(zdt.withPlainTime("08:00").toString());
console.log(zdt.withCalendar("japanese").toString());
console.log(zdt.startOfDay().toString());
console.log(zdt.getTimeZoneTransition("next").toString());
```

Output:

```text
2026-05-17T08:00:00+02:00[Europe/Oslo]
2026-05-17T14:30:00+02:00[Europe/Oslo][u-ca=japanese]
2026-05-17T00:00:00+02:00[Europe/Oslo]
2026-10-25T02:00:00+01:00[Europe/Oslo]
```

###  code snipet 12

**subtract() dan round()**

Mengurangi durasi dan membulatkan ke satuan tertentu.

```javascript
const zdt = Temporal.ZonedDateTime.from("2026-05-17T14:30:00[Europe/Oslo]");

console.log(zdt.subtract({ days: 2 }).toString());
console.log(zdt.round({ smallestUnit: "hour" }).toString());
```

Output:

```text
2026-05-15T14:30:00+02:00[Europe/Oslo]
2026-05-17T15:00:00+02:00[Europe/Oslo]
```

###  code snipet 13

**compare() dan equals()**

`compare()` hanya membandingkan momen, sedangkan `equals()` juga memeriksa zona waktu dan kalender.

```javascript
const zdt = Temporal.ZonedDateTime.from("2026-05-17T14:30:00[Europe/Oslo]");

const tokyo = zdt.withTimeZone("Asia/Tokyo");

console.log(Temporal.ZonedDateTime.compare(zdt, tokyo));
console.log(zdt.equals(tokyo));
```

Output:

```text
0
false
```

###  code snipet 14

**Method format**

`toString()`, `toJSON()`, `toLocaleString()`, dan `valueOf()` yang sengaja melempar error.

```javascript
const zdt = Temporal.ZonedDateTime.from("2026-05-17T14:30:00[Europe/Oslo]");

console.log(zdt.toString());
console.log(zdt.toJSON());
console.log(zdt.toLocaleString("id-ID"));
try {
  zdt.valueOf();
} catch (e) {
  console.log(e.name);
}
```

Output:

```text
2026-05-17T14:30:00+02:00[Europe/Oslo]
2026-05-17T14:30:00+02:00[Europe/Oslo]
17/5/2026, 14.30.00 GMT+2
TypeError
```

###  code snipet 15

**Properties**

Semua property pada tabel referensi halaman.

```javascript
const zdt = Temporal.ZonedDateTime.from("2026-05-17T14:30:00[Europe/Oslo]");

const props = [
  "calendarId", "day", "dayOfWeek", "dayOfYear", "daysInMonth",
  "daysInWeek", "daysInYear", "epochMilliseconds", "epochNanoseconds",
  "era", "eraYear", "hour", "hoursInDay", "inLeapYear", "microsecond",
  "millisecond", "minute", "month", "monthCode", "monthsInYear",
  "nanosecond", "offset", "offsetNanoseconds", "second", "timeZoneId",
  "weekOfYear", "year", "yearOfWeek"
];

for (const p of props) console.log(`${p}: ${zdt[p]}`);
```

Output:

```text
calendarId: iso8601
day: 17
dayOfWeek: 7
dayOfYear: 137
daysInMonth: 31
daysInWeek: 7
daysInYear: 365
epochMilliseconds: 1779021000000
epochNanoseconds: 1779021000000000000
era: undefined
eraYear: undefined
hour: 14
hoursInDay: 24
inLeapYear: false
microsecond: 0
millisecond: 0
minute: 30
month: 5
monthCode: M05
monthsInYear: 12
nanosecond: 0
offset: +02:00
offsetNanoseconds: 7200000000000
second: 0
timeZoneId: Europe/Oslo
weekOfYear: 20
year: 2026
yearOfWeek: 2026
```

## Security and Privacy

- Jam `02:30` pada 29 Maret 2026 tidak pernah ada di Oslo. Secara default Temporal menggesernya. Gunakan `disambiguation: "reject"` untuk menolaknya.

```javascript
try {
  Temporal.ZonedDateTime.from(
    "2026-03-29T02:30:00[Europe/Oslo]",
    { disambiguation: "reject" }
  );
} catch (e) {
  console.log(e.name);
}
```

Output:

```text
RangeError
```

- Zona waktu dapat memberi petunjuk lokasi pengguna, jadi simpan hanya bila diperlukan.
- Untuk keputusan keamanan, gunakan waktu server, bukan jam perangkat pengguna.

## Technical Summary

- Objek bersifat *immutable*. Semua method pembaruan menghasilkan objek baru.
- `add({ days: 1 })` mempertahankan jam lokal, sedangkan `add({ hours: 24 })` menghitung 24 jam nyata.
- Simpan nilai lengkap dengan nama zona waktu IANA, bukan hanya offset.

## Spesifications

| Nama | Keterangan |
| --- | --- |
| ECMAScript (proposal Temporal) | Stage 4, dijadwalkan masuk ES2027 |
| RFC 9557 | Format string dengan anotasi zona waktu |
| IANA Time Zone Database | Nama dan aturan zona waktu |
| RFC 5545 | Standar kalender (iCalendar) |

## Compability

| Lingkungan | Dukungan native | Sejak |
| --- | --- | --- |
| Firefox | Ya | 139 |
| Chrome dan Edge | Ya | 144 |
| Safari (macOS dan iOS) | Ya | 27.3 |
| Node.js | Ya | 26 |

Untuk versi lama, gunakan polyfill seperti `temporal-polyfill` atau `@js-temporal/polyfill`.

## Reference

- Ross, S. J. (2026, December 4). *JavaScript Temporal is here: Can you use it yet?* RealJS. https://realjs.com/javascript-temporal/
- The Machine Herald. (2026, December). *Safari 27.3 makes Temporal baseline across major browsers, while CSS @function and if() still lack Firefox support*. https://machineherald.io/article/2026-12/22-safari-273-makes-temporal-baseline-across-major-browsers-while-css-function-and-if-still-lack-firefox-support/
- W3Schools. (n.d.). *JavaScript Temporal.ZonedDateTime*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_temporal_zoneddatetime.asp
