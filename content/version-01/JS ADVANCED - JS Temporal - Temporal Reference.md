----
date: 2026-12-28 10:37:00 +0700
title: "JavaScript Temporal Reference"
group: "JavaScript"
sorts: 3
terms: "query language"
owner: "Firsya Faridah"
description: "Temporal objects, methods, and properties for handling dates and times."
---

## General

Temporal adalah kumpulan objek di JavaScript untuk mengolah tanggal, waktu, dan durasi.

### Objek utama

- `Temporal.Duration`: lamanya waktu
- `Temporal.Now`: waktu saat ini
- `Temporal.Instant`: satu titik waktu yang pasti, tidak bergantung zona waktu
- `Temporal.ZonedDateTime`: tanggal dan waktu pada zona waktu tertentu
- `Temporal.PlainDate`: tanggal saja
- `Temporal.PlainTime`: jam saja
- `Temporal.PlainDateTime`: tanggal dan jam
- `Temporal.PlainYearMonth`: tahun dan bulan
- `Temporal.PlainMonthDay`: bulan dan tanggal

### Operasi yang umum

- Membuat objek: `from()` atau `new`
- Menghitung: `add()`, `subtract()`, `round()` menghasilkan objek baru
- Membandingkan: `compare()`, `equals()`, `since()`, `until()`
- Mengubah jadi teks: `toString()`, `toJSON()`, `toLocaleString()`

Tidak semua objek memiliki semua operasi di atas.

### Contoh dari W3Schools (Diadaptasi)

#### ZonedDateTime

```javascript
const z = Temporal.ZonedDateTime.from("2026-05-17T14:30:00[Europe/Oslo]");
console.log(z.toString());
```

Output:

```text
2026-05-17T14:30:00+02:00[Europe/Oslo]
```

#### PlainDate

```javascript
const tanggal = new Temporal.PlainDate(2026, 5, 17);
console.log(tanggal.toString());
```

Output:

```text
2026-05-17
```

#### PlainDateTime

```javascript
const jadwal = new Temporal.PlainDateTime(2026, 5, 1, 14, 30);
console.log(jadwal.toString());
```

Output:

```text
2026-05-01T14:30:00
```

## Attribute

- **Duration:** `years`, `months`, `weeks`, `days`, `hours`, `minutes`, `seconds`, `milliseconds`, `microseconds`, `nanoseconds`, `sign`, `blank`
- **PlainDate:** `year`, `month`, `day`, `dayOfWeek`, `dayOfYear`, `weekOfYear`, `daysInMonth`, `daysInYear`, `inLeapYear`
- **PlainTime:** `hour`, `minute`, `second`, `millisecond`, `microsecond`, `nanosecond`
- **PlainDateTime:** gabungan properti tanggal dan jam
- **ZonedDateTime:** properti tanggal dan jam, ditambah `timeZoneId`, `offset`, `epochMilliseconds`
- **PlainMonthDay:** `monthCode`, `day`

## Example

### Code snippet 1: Menghitung sisa hari

```javascript
const hariIni = Temporal.PlainDate.from("2026-12-28");
const tahunBaru = Temporal.PlainDate.from("2027-01-01");
console.log(hariIni.until(tahunBaru).days);
```

Output:

```text
4
```

### Code snippet 2: Batas pengembalian buku

```javascript
const pinjam = Temporal.PlainDate.from("2026-12-28");
console.log(pinjam.add({ days: 7 }).toString());
```

Output:

```text
2027-01-04
```

### Code snippet 3: Membandingkan tenggat

```javascript
const kumpul = Temporal.PlainDate.from("2026-12-30");
const batas = Temporal.PlainDate.from("2026-12-31");
console.log(Temporal.PlainDate.compare(kumpul, batas));
```

Output:

```text
-1
```

Hasil `-1` berarti tanggal pertama lebih awal.

### Code snippet 4: Informasi sebuah tanggal

```javascript
const d = Temporal.PlainDate.from("2028-02-10");
console.log(d.inLeapYear);
console.log(d.daysInMonth);
```

Output:

```text
true
29
```

### Code snippet 5: Mengubah durasi ke menit

```javascript
const belajar = Temporal.Duration.from({ hours: 2, minutes: 30 });
console.log(belajar.total({ unit: "minutes" }));
```

Output:

```text
150
```

## Security and Privacy

Zona waktu pengguna (`Temporal.Now.timeZoneId()`) dapat memberi petunjuk tentang lokasinya. Kumpulkan hanya jika diperlukan.

## Technical Summary

- Objek Temporal tidak bisa diubah (*immutable*).
- Tipe `Plain` tidak menyimpan zona waktu.

## Spesifications

Temporal adalah bagian dari standar ECMAScript yang dikembangkan lewat proposal TC39.

## Compability

| Lingkungan | Versi minimum |
|---|---|
| Chrome | 144 |
| Edge | 144 |
| Firefox | 139 |
| Safari | 27.3 |
| Node.js | 26 |

Versi yang lebih lama memerlukan polyfill, misalnya `@js-temporal/polyfill`.

## Reference

- W3Schools. (n.d.). *JavaScript Temporal reference*. https://www.w3schools.com/js/js_temporal_reference.asp

