---
date: 2026-12-26T11:30:00+07:00
title: "JavaScript Temporal PlainDate"
group: "JavaScript"
sorts: 296
terms: "programing"
owner: Rio Surya Saputra
description: "Tanggal tanpa waktu dengan Temporal.PlainDate"
---

## General
`Temporal.PlainDate` mewakili tanggal kalender saja (tahun, bulan, hari), tanpa jam dan zona waktu. Cocok untuk tanggal lahir, hari libur, atau tenggat.

- Dibuat dengan `new Temporal.PlainDate(tahun, bulan, hari)`, `Temporal.PlainDate.from()`, atau `Temporal.Now.plainDateISO()` untuk tanggal hari ini.
- Nomor bulan dimulai dari 1, berbeda dengan objek `Date`.
- `add()` dan `subtract()` menambah atau mengurangi waktu.
- `since()` dan `until()` menghitung selisih, `with()` mengganti sebagian nilai.
- `compare()` menghasilkan -1, 0, atau 1; `equals()` menghasilkan true atau false.
- Setiap operasi menghasilkan objek baru; objek lama tidak berubah.

> Catatan: contoh memakai polyfill `@js-temporal/polyfill` agar bisa berjalan di Node.js yang belum mendukung Temporal. Di browser yang sudah mendukung, baris `require` tidak diperlukan.

## Attribute
- `year`, `month`, `day`
- `dayOfWeek`, `daysInMonth`, `inLeapYear`
- `add()`, `subtract()`, `since()`, `until()`
- `with()`, `compare()`, `equals()`

## Example
### code snipet 1: Membuat tanggal

```javascript
const { Temporal } = require("@js-temporal/polyfill");
const a = new Temporal.PlainDate(2026, 5, 17);
const b = Temporal.PlainDate.from("2026-08-17");
console.log(a.toString());
console.log(b.toString());
```

**Output:**

```text
2026-05-17
2026-08-17
```

### code snipet 2: Menambah dan mengurangi hari

```javascript
const { Temporal } = require("@js-temporal/polyfill");
const t = Temporal.PlainDate.from("2026-05-17");
console.log(t.add({ days: 7 }).toString());
console.log(t.subtract({ days: 7 }).toString());
```

**Output:**

```text
2026-05-24
2026-05-10
```

### code snipet 3: Menghitung selisih

```javascript
const { Temporal } = require("@js-temporal/polyfill");
const mulai = Temporal.PlainDate.from("2026-05-01");
const akhir = Temporal.PlainDate.from("2026-05-17");
console.log(akhir.since(mulai).days);
```

**Output:**

```text
16
```

### code snipet 4: Mengganti sebagian tanggal dan membaca properti

```javascript
const { Temporal } = require("@js-temporal/polyfill");
const t = Temporal.PlainDate.from("2026-05-17").with({ month: 12, day: 25 });
console.log(t.toString());
console.log(t.dayOfWeek, t.daysInMonth, t.inLeapYear);
```

**Output:**

```text
2026-12-25
5 31 false
```

### code snipet 5: Membandingkan tanggal

```javascript
const { Temporal } = require("@js-temporal/polyfill");
const x = Temporal.PlainDate.from("2026-02-17");
const y = Temporal.PlainDate.from("2026-03-01");
console.log(Temporal.PlainDate.compare(x, y));
console.log(x.equals(y));
```

**Output:**

```text
-1
false
```

## Security and Privacy
Tanggal lahir adalah data pribadi; simpan dan tampilkan seperlunya.

## Technical Summary
Objek bersifat immutable dan tidak menyimpan zona waktu.

## Spesifications
Bagian dari Temporal API; contoh memakai @js-temporal/polyfill 0.5.1.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Firefox | didukung mulai versi 139 |
| Chrome | didukung mulai versi 144 |
| Safari | belum didukung penuh, cek status terbaru |
| Node.js lama | perlu polyfill |

## Reference
- W3Schools. (2026). *JavaScript Temporal PlainDate*. https://www.w3schools.com/js/js_temporal_plain.asp
