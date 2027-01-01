---
Date: 2026-12-28T09:00:00+07:00
Title: "JavaScript Temporal Compare"
Group: JavaScript
Sorts: 287
Terms: "Programing"
Owner: Nur Adelia Sispa
Description: "Explanation of how to compare dates and times with Temporal along with code examples."
---

## General

Temporal adalah fitur JavaScript untuk mengolah tanggal dan waktu. Objek temporal tidak dibandingkan dengan `<`, `>`, atau `===`, melainkan dengan `compare()` dan `equals()`.

`compare()` menghasilkan `-1` jika nilai pertama lebih awal atau lebih kecil, `0` jika sama, dan `1` jika lebih akhir atau lebih besar. `equals()` menghasilkan `true` atau `false`.

## Atribute

| Istilah | Penjelasan |
|---|---|
| `compare()` | Membandingkan urutan dua nilai |
| `equals()` | Mengecek apakah dua nilai sama |
| `PlainDate` | Tanggal tanpa waktu |
| `PlainTime` | Waktu tanpa tanggal |
| `Duration` | Lama waktu |

## Example 

Bentuk umum:

```javascript
Temporal.PlainDate.compare(tanggal1, tanggal2);
tanggal1.equals(tanggal2);
```

### code snipet 1

Membandingkan dua tanggal.

```javascript
const uts = Temporal.PlainDate.from("2026-12-28");
console.log(Temporal.PlainDate.compare (uts, uas));
```

Output:

```
-1
```

### code snipet 2

Mengecek hari ulang tahun

```javascript
const lahir = Temporal.PlainDate.from("2026-03-10");
const acara = Temporal.PlainDate.from("2026-03-10");
console.log(lahir.equals(acara));
```

Output:

```
true
```

### code snipet 3

Mengurutkan tenggat tugas.

```javascript
const tugas = ["2027-01-10", "2026-12-30", "2027-01-02"].map((t) => Temporal.PlainDate.from(t)
);
tugas.sort(Temporal.PlainDate.compare);
console.log(tugas.join(", "));
```

Output:

```
2026-12-30, 2027-01-02, 2027-01-10
```

### code snipet 4

Membandingkan jam.

```javascript
const datang = Temporal.PlainTime.from("08:30");
const masuk = Temporal.PlainTime.from("07:45");
console.log(Temporal.PlainTime.compare (datang, masuk));
```

Output:

```
1
```

### code snipet 5

Membandingkan lama perjalanan.

```javascript
const naikBus = Temporal.Duration.from({ minutes: 90 });
const naikKereta = Temporal.Duration.from({ hours: 1 });
console.log(Temporal.Duration.compare( naikBus, naikKereta));
```

Output:

```
1
```

## Security and Privacy

- Tanggal lahir dan jadwal termasuk data pribadi, jadi simpan dan tampilkan seperlunya.
- Periksa format tanggal dari input pengguna sebelum diproses.

## Technical Summary

- `compare()` bisa langsung digunakan sebagai fungsi pembanding di `sort()`.
- Bandingkan nilai dengan jenis Temporal yang sama.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Objek | `Temporal` |
| Status | Proposal TC39 tahap 4 |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Chrome, Edge | Ya | Mulai versi 144 |
| Firefox | Ya | Mulai versi 139 |
| Safari | Belum |  Perlu polyfill |
| Node.js | Ya | Mulai versi 26 |

## Reference

- W3Schools. (n.d.). JavaScript Temporal. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_temporal.asp
