---
date: 2026-12-27T09:00:00+07:00
title: "JavaScript Temporal Since and Until"
group: "JavaScript"
sorts: 302
terms: "programming"
owner: Pasha Haikal Rabbaani
description: "Calculating the duration between two dates or times with since() and until()."
---

## General

### `since()` dan `until()` pada JavaScript
`since()` menghitung durasi sejak dua tanggal.

`until()` menghitung durasi hingga dua tanggal.

`since()` dan `until()` pada dasarnya merupakan kebalikan satu sama lain.

Semua objek tanggal temporal (kecuali `PlainMonthDay`) memiliki metode `since()` sendiri:
* `plaindate.since(plaindate)`
* `plaintime.since(plaintime)`
* `plainyearmonth.since(plainyearmonth)`
* `plaindatetime.since(plaindatetime)`
* `zoneddatetime.since(zoneddatetime)`
* `instant.since(instant)`

Semua objek tanggal temporal (kecuali `PlainMonthDay`) memiliki metode `until()` sendiri:
* `plaindate.until(plaindate)`
* `plaintime.until(plaintime)`
* `plainyearmonth.until(plainyearmonth)`
* `plaindatetime.until(plaindatetime)`
* `zoneddatetime.until(zoneddatetime)`
* `instant.until(instant)`


### JavaScript Temporal `since()`
`since()` menghitung durasi di antara dua tanggal temporal.

**Sintaks**
```javascript
t1.since(t2, options)
```

**Artinya**
Pada waktu `t1`, berapa banyak waktu yang telah berlalu sejak waktu `t2`?

**Contoh**
```javascript
const start = Temporal.PlainDate.from("2026-05-01");
const end = Temporal.PlainDate.from("2026-05-17");

const duration = start.since(end);
```

>Metode `since()` mengembalikan objek `Temporal.Duration` yang merepresentasikan waktu yang telah berlalu.

>Durasinya bernilai positif jika tanggal "lainnya" berada di masa lalu.

>Durasinya bernilai negatif jika tanggal "lainnya" berada di masa depan.


### JavaScript Temporal `until()`
Metode `until()` menghitung durasi di antara dua tanggal temporal.

Metode `until()` pada dasarnya adalah kebalikan dari metode `since()`.

**Sintaks**
```javascript
t1.until(t2, options)
```

**Artinya**
Pada waktu `t1`, berapa lama lagi hingga `t2`?

**Contoh**
```javascript
const start = Temporal.PlainDate.from("2026-05-01");
const end = Temporal.PlainDate.from("2026-05-17");

const duration = start.until(end);
```


### Perbandingan Temporal `since()` vs `until()`
Kedua metode ini saling berlawanan.

| Metode | Makna |
| :--- | :--- |
| `a.since(b)` | waktu dari `b` → `a` |
| `a.until(b)` | waktu dari `a` → `b` |

**Contoh**
```javascript
const start = Temporal.PlainDate.from("2026-05-01");
const end = Temporal.PlainDate.from("2026-05-17");

const duration1 = start.since(end);
const duration2 = start.until(end);
```

Anggap:
* `since` = masa lalu (*since yesterday*)
* `until` = masa depan (*until tomorrow*)


### Parameter `options`
**Contoh**
```javascript
const wedding = Temporal.PlainDate.from("2000-05-17");
const today = Temporal.Now.plainDateISO();

const duration = today.since(wedding);
```

Metode `since()` mengembalikan jumlah total hari, tetapi dapat digunakan opsi `largestUnit` untuk memecahnya menjadi tahun dan bulan:

**Contoh**
```javascript
const wedding = Temporal.PlainDate.from("2000-05-17");
const today = Temporal.Now.plainDateISO();

const duration = today.since(wedding, {largestUnit:'years'});
```


### `PlainTime` `since()`
**Contoh: Plain Time**
```javascript
const start = Temporal.PlainTime.from("09:00");
const end = Temporal.PlainTime.from("17:30");

const duration = end.since(start);
```


### `ZonedDateTime` `since()`
Metode `since()` menghitung durasi di antara dua tanggal temporal.

**Sintaks**
```javascript
t1.since(t2, options)
```

**Contoh: ZonedDateTime**
```javascript
const start = Temporal.ZonedDateTime.from(
"2026-02-17T09:00:00+01:00[Europe/Oslo]");

const end = Temporal.ZonedDateTime.from(
"2026-02-17T17:30:00+01:00[Europe/Oslo]");

const duration = end.since(start);
```

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | JavaScript |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | Temporal Arithmetic |
| Materi lanjutan | Temporal Compare |
| Tags | -- |

## Example

### Code Snippet 1: Menghitung Selisih Hari dengan `until()`
```javascript
const hariIni = Temporal.PlainDate.from("2026-12-24");
const tahunBaru = Temporal.PlainDate.from("2027-01-01");

const selisih = hariIni.until(tahunBaru);
console.log(`Sisa hari menuju 2027: ${selisih.days} hari`);
```
**Output:**
```text
Sisa hari menuju 2027: 8 hari
```

### Code Snippet 2: Menghitung Selisih Waktu Sejak Kejadian dengan `since()`
```javascript
const rilis = Temporal.PlainDate.from("2026-12-01");
const sekarang = Temporal.PlainDate.from("2026-12-24");

const durasi = sekarang.since(rilis);
console.log(`Sudah berlalu: ${durasi.days} hari (${durasi.toString()})`);
```
**Output:**
```text
Sudah berlalu: 23 hari (P23D)
```

### Code Snippet 3: Menggunakan Opsi `largestUnit: "years"`
```javascript
const mulaiKuliah = Temporal.PlainDate.from("2024-09-01");
const tanggalCek = Temporal.PlainDate.from("2026-12-24");

const lama = mulaiKuliah.until(tanggalCek, { largestUnit: "years" });
console.log(`${lama.years} tahun, ${lama.months} bulan, ${lama.days} hari`);
```
**Output:**
```text
2 tahun, 3 bulan, 23 hari
```

### Code Snippet 4: Selisih Jam dan Menit pada `PlainDateTime`
```javascript
const mulai = Temporal.PlainDateTime.from("2026-12-24T09:00:00");
const selesai = Temporal.PlainDateTime.from("2026-12-24T11:30:00");

const durasi = mulai.until(selesai, { largestUnit: "hours" });
console.log(`Durasi rapat: ${durasi.hours} jam ${durasi.minutes} menit`);
```
**Output:**
```text
Durasi rapat: 2 jam 30 menit
```

### Code Snippet 5: Menangani Hasil Negatif Saat Tanggal Terlewat
```javascript
const tenggat = Temporal.PlainDate.from("2026-12-20");
const kumpul = Temporal.PlainDate.from("2026-12-24");

const sisa = kumpul.until(tenggat);
console.log("Durasi ISO:", sisa.toString());
console.log("Jumlah hari:", sisa.days);
```
**Output:**
```text
Durasi ISO: -P4D
Jumlah hari: -4
```

## Technical Summary

--

## Specifications

--

## Compatibility

--

## Reference

- W3Schools. (n.d.). *JS temporal differences*. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_temporal_differences.asp
