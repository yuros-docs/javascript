---
date: 2026-12-28T12:00:00+07:00
title: "JavaScript Temporal Arithmetic"
group: "JavaScript"
sorts: 286
terms: "programing"
owner: "Davina Shafa Malika"
description: "Safely adding and subtracting dates and times with JavaScript Temporal"
---

## General

**Temporal** menyediakan cara yang lebih andal untuk menghitung tanggal dan waktu dibanding objek `Date` lama.

### `add()` dan `subtract()`
`add()` memajukan waktu dan `subtract()` memundurkannya. Keduanya menerima durasi, misalnya `{ days: 10 }`, dan bisa menggabungkan beberapa satuan dari `years` sampai `nanoseconds`, sesuai jenis objeknya. Hampir semua objek Temporal mendukungnya, kecuali `PlainMonthDay`.

### Immutable
Objek asli tidak berubah. Setiap operasi menghasilkan objek baru.

### Batas Bulan dan Tahun Kabisat
Temporal memperhitungkan jumlah hari tiap bulan. Jika tanggal hasil tidak ada, secara bawaan ia disesuaikan ke tanggal valid terdekat, misalnya 29 Februari 2024 ditambah 1 tahun menjadi 28 Februari 2025. Dengan opsi `overflow: "reject"`, Temporal akan menampilkan error.

### `Instant` dan `ZonedDateTime`
`Instant` hanya bisa dihitung dengan satuan waktu seperti jam, menit, dan detik. `ZonedDateTime` memperhitungkan zona waktu, termasuk perubahan DST (*Daylight Saving Time*).

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Temporal Arithmetic |
| Bahasa | JavaScript |
| Tingkat | Menengah |
| Prasyarat | Objek JavaScript dan dasar Temporal |
| Jalur materi | JS ADVANCED → JS Temporal → Temporal Arithmetic |

## Example

###  code snipet 1: Tenggat Tugas
```javascript
const hariIni = Temporal.PlainDate.from("2026-12-28");
const tenggat = hariIni.add({ days: 7 });
console.log(tenggat.toString()); // 2027-01-04
```

###  code snipet 2: Mundur 10 Hari
```javascript
const acara = Temporal.PlainDate.from("2027-01-05");
const persiapan = acara.subtract({ days: 10 });
console.log(persiapan.toString()); // 2026-12-26
```

###  code snipet 3: Tagihan Bulan Berikutnya
```javascript
const tagihan = Temporal.PlainDate.from("2027-01-31");
console.log(tagihan.add({ months: 1 }).toString()); // 2027-02-28
```

###  code snipet 4: Jam Selesai Ujian
```javascript
const mulai = Temporal.PlainDateTime.from("2026-12-28T08:00:00");
const selesai = mulai.add({ hours: 1, minutes: 30 });
console.log(selesai.toString()); // 2026-12-28T09:30:00
```

###  code snipet 5: Menolak Tanggal Tidak Valid
```javascript
const kabisat = Temporal.PlainDate.from("2024-02-29");

try {
  kabisat.add({ years: 1 }, { overflow: "reject" });
} catch (error) {
  console.log("Tanggal tidak valid"); // Tanggal tidak valid
}
```

## Security and Privacy

- Jam perangkat pengguna bisa diubah, jadi tenggat penting harus diperiksa di server.
- Informasi zona waktu dapat menjadi petunjuk lokasi pengguna, simpan hanya jika perlu.

## Technical Summary

- `add()` dan `subtract()` mengembalikan objek baru.
- Nilai `overflow` bawaan adalah `"constrain"` (disesuaikan).

## Spesifications

- Standar: TC39 Temporal
- Bahasa: JavaScript
- Kebutuhan: bawaan di lingkungan yang sudah mendukung, selain itu perlu polyfill

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Chrome dan Edge | Ya | Versi 144 ke atas |
| Firefox | Ya | Versi 139 ke atas |
| Safari | Ya | Versi 27.3 ke atas |
| Node.js | Ya | Versi 26 ke atas |
| Versi lama | Tidak | Gunakan polyfill |

## Reference

- Mozilla. (n.d.). *Temporal*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal
- W3Schools. (n.d.). *JavaScript Temporal arithmetic*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_temporal_arithmetic.asp
