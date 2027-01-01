---
date: 2026-12-28T12:00:00+07:00
title: "JavaScript Temporal Code Challenge"
group: "JavaScript"
sorts: 285
terms: "programing"
owner: "Davina Shafa Malika"
description: "A short coding challenge for practicing dates with JavaScript Temporal"
---

## General

Tantangan ini menguji pemahaman dasar Temporal dengan menghitung sebuah perjalanan.

### Instruksi
Di dalam elemen `<script>`:

1. Buat konstanta `start` untuk tanggal 17 Mei 2026 dengan `Temporal.PlainDate.from()`.
2. Buat konstanta `end`, yaitu 10 hari setelah `start`, dengan `add()`.
3. Buat konstanta `trip` berisi selisih `start` ke `end` dengan `until()`.
4. Tampilkan kedua tanggal dan `trip.days` pada elemen ber-`id` `demo`.

### Jawaban
```html
<p id="demo"></p>
<script>
const start = Temporal.PlainDate.from("2026-05-17");
const end = start.add({ days: 10 });
const trip = start.until(end);

document.getElementById("demo").textContent =
  start.toString() + " to " + end.toString() + " is " + trip.days + " days.";
</script>
```

Hasil: `2026-05-17 to 2026-05-27 is 10 days.`

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Code Challenge Temporal |
| Bahasa | JavaScript |
| Tingkat | Pemula |
| Prasyarat | `PlainDate`, `add()`, `until()` |
| Jalur materi | JS ADVANCED → JS Temporal → Code Challenge |

## Example

###  code snipet 1: Durasi Liburan
```javascript
const mulai = Temporal.PlainDate.from("2026-12-20");
const selesai = Temporal.PlainDate.from("2027-01-03");
console.log(mulai.until(selesai).days); // 14
```

###  code snipet 2: Hitung Mundur Tahun Baru
```javascript
const hariIni = Temporal.PlainDate.from("2026-12-28");
const tahunBaru = Temporal.PlainDate.from("2027-01-01");
console.log(hariIni.until(tahunBaru).days + " hari lagi"); // 4 hari lagi
```

###  code snipet 3: Jatuh Tempo Buku
```javascript
const pinjam = Temporal.PlainDate.from("2027-01-04");
const kembali = pinjam.add({ weeks: 2 });
console.log(kembali.toString()); // 2027-01-18
```

###  code snipet 4: Lama Sejak Pendaftaran
```javascript
const daftar = Temporal.PlainDate.from("2026-12-01");
const sekarang = Temporal.PlainDate.from("2026-12-28");
console.log(sekarang.since(daftar).days); // 27
```

###  code snipet 5: Membandingkan Dua Tanggal
```javascript
const a = Temporal.PlainDate.from("2027-03-01");
const b = Temporal.PlainDate.from("2027-02-15");
console.log(Temporal.PlainDate.compare(a, b)); // 1 (a setelah b)
```

## Security and Privacy

- Tantangan ini tidak memakai data pribadi.
- Untuk menampilkan teks biasa, `textContent` lebih aman daripada `innerHTML`.

## Technical Summary

- `add()` menghasilkan tanggal baru tanpa mengubah `start`.
- `until()` menghasilkan objek `Temporal.Duration`. Pada `PlainDate`, satuan terbesar bawaannya adalah hari.

## Spesifications

- Standar: TC39 Temporal
- Bahasa: HTML dan JavaScript

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Chrome dan Edge | Ya | Versi 144 ke atas |
| Firefox | Ya | Versi 139 ke atas |
| Safari | Ya | Versi 27.3 ke atas |
| Versi lama | Tidak | Gunakan polyfill |

## Reference

- Mozilla. (n.d.). *Temporal.PlainDate*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal/PlainDate
- W3Schools. (n.d.). *JavaScript Temporal code challenge*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_challenges_temporal.asp
