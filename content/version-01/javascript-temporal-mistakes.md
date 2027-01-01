---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Temporal Mistakes"
group: "JS Temporal"
sorts: 294
terms: "programing"
owner: Leon Razan Armani
description: "Guide to 11 common mistakes when using the JavaScript Temporal API—covering time zones, comparisons, immutability, valueOf(), and type selection—with 5 verified code examples and outputs."
---

## General

API `Temporal` sangat kuat untuk menangani tanggal dan waktu modern di JavaScript, namun bisa terasa membingungkan pada awalnya. Prinsip dasar untuk menghindari bug adalah selalu memilih tipe `Temporal` yang tepat, menghindari konversi implisit, menangani zona waktu secara eksplisit, memakai `compare()` alih-alih `<`/`>`, serta mengingat bahwa semua objek `Temporal` bersifat *immutable*.

### Kesalahan Umum dan Cara Menghindarinya

1. **Lupa Menyertakan UTC (`Z`) pada `Instant`:** `Temporal.Instant` wajib menyertakan `Z` atau *offset* UTC (seperti `+02:00`).
   ```javascript
   // Salah:  Temporal.Instant.from("2026-05-17T14:30:00");
   // Benar:
   const instant = Temporal.Instant.from("2026-05-17T14:30:00Z");
   ```

2. **Menggunakan `PlainDateTime` dengan Zona Waktu:** `PlainDateTime` tidak mendukung zona waktu maupun `Z`.
   ```javascript
   // Salah:  Temporal.PlainDateTime.from("2026-05-17T14:30:00Z");
   // Benar:
   const date = Temporal.PlainDateTime.from("2026-05-17T14:30:00");
   ```

3. **Membandingkan Tipe yang Berbeda (`compare()` & `equals()`):** Mencampur `PlainDate` dengan `Instant` akan gagal; samakan tipenya (misalnya memakai `toPlainDate()`).
   ```javascript
   const d1 = Temporal.PlainDate.from("2026-05-17");
   const d2 = Temporal.PlainDateTime.from("2026-05-17T14:30");

   Temporal.PlainDate.compare(d1, d2);
   d1.equals(d2.toPlainDate());
   ```

4. **Menggunakan `==`, `===`, `<`, atau `>`:** Operator `==`/`===` hanya membandingkan referensi (bernilai `false` walau nilainya sama), sedangkan `<` dan `>` melempar `TypeError`. Gunakan `Temporal.PlainDate.compare(d1, d2)`.

5. **Mengharapkan Perubahan Langsung (*Expecting Mutation*):** Objek `Temporal` bersifat *immutable*, sehingga hasil metode seperti `add()` wajib ditampung pada variabel baru:
   ```javascript
   const date = Temporal.PlainDate.from("2026-05-17");
   const next = date.add({ months: 1 });
   ```

6. **Memanggil `valueOf()`:** Objek `Temporal` tidak dapat dikonversi secara implisit ke angka, sehingga `date.valueOf()` melempar `TypeError`.

7. **Menggunakan `Instant` untuk Waktu Lokal:** `Temporal.Now.instant()` selalu mengembalikan UTC. Untuk waktu lokal, gunakan `Temporal.Now.zonedDateTimeISO()`.

8. **Menggunakan `PlainDate` untuk Data yang Memiliki Jam:** `PlainDate` membuang komponen jam secara diam-diam (*silently dropped*). Gunakan `Temporal.PlainDateTime.from("2026-05-17T14:30")` bila jam diperlukan.

9. **Lupa Zona Waktu pada `ZonedDateTime`:** `ZonedDateTime` mewajibkan zona waktu, misalnya:
   ```javascript
   Temporal.ZonedDateTime.from("2026-05-17T14:30:00+02:00[Europe/Oslo]");
   ```

## Attribute

Tabel pemilihan enam tipe utama `Temporal` sesuai peruntukannya:

| Tipe `Temporal` | Kegunaan | Aturan Penting |
| :--- | :--- | :--- |
| `Temporal.Instant` | Titik waktu pasti (UTC) | Wajib menyertakan `Z` atau *offset* UTC; tidak mewakili waktu lokal |
| `Temporal.PlainDate` | Hanya tanggal (tanpa jam & zona waktu) | Membuang komponen jam secara diam-diam jika ada di string |
| `Temporal.PlainTime` | Hanya jam/waktu (tanpa tanggal & zona) | Tidak menyimpan informasi tanggal atau zona waktu |
| `Temporal.PlainDateTime` | Tanggal + jam saja (tanpa zona waktu) | Tidak menerima penanda `Z` / zona waktu |
| `Temporal.ZonedDateTime` | Tanggal + jam + zona waktu | Wajib menyertakan zona waktu IANA seperti `[Asia/Jakarta]` |
| `Temporal.Duration` | Rentang atau lama waktu saja | Digunakan bersama metode imutabel seperti `add()` / `subtract()` |

**Metode Kunci:** `from()`, `compare()`, `equals()`, `add()`, `toPlainDate()`, `toZonedDateTimeISO()`, `Temporal.Now.zonedDateTimeISO()`.

## Example

### code snipet 1

**Kesalahan Zona Waktu pada `Instant` vs `PlainDateTime`**

```javascript
try {
  Temporal.Instant.from("2026-08-17T10:00:00");
} catch (err) {
  console.log("Instant tanpa Z/offset ->", err.name);
}

const instantBenar = Temporal.Instant.from("2026-08-17T10:00:00+07:00");
console.log("Instant benar (UTC)    ->", instantBenar.toString());

try {
  Temporal.PlainDateTime.from("2026-08-17T10:00:00Z");
} catch (err) {
  console.log("PlainDateTime dengan Z ->", err.name);
}

const plainBenar = Temporal.PlainDateTime.from("2026-08-17T10:00:00");
console.log("PlainDateTime benar    ->", plainBenar.toString());
```

Output:
```text
Instant tanpa Z/offset -> RangeError
Instant benar (UTC)    -> 2026-08-17T03:00:00Z
PlainDateTime dengan Z -> RangeError
PlainDateTime benar    -> 2026-08-17T10:00:00
```

### code snipet 2

**Perbandingan dengan `compare()` dan `equals()` vs Operator Biasa & `valueOf()`**

```javascript
const tgl1 = Temporal.PlainDate.from("2026-08-17");
const tgl2 = Temporal.PlainDate.from("2026-08-17");
const tgl3 = Temporal.PlainDateTime.from("2026-08-20T08:30:00");

console.log("tgl1 === tgl2                   ->", tgl1 === tgl2);
console.log("tgl1 == tgl2                    ->", tgl1 == tgl2);

try {
  console.log(tgl1 < tgl2);
} catch (err) {
  console.log("tgl1 < tgl2                     ->", err.name);
}

try {
  tgl1.valueOf();
} catch (err) {
  console.log("tgl1.valueOf()                  ->", err.name);
}

console.log("compare(tgl1, tgl2)             ->", Temporal.PlainDate.compare(tgl1, tgl2));
console.log("compare(tgl1, tgl3)             ->", Temporal.PlainDate.compare(tgl1, tgl3));
console.log("tgl1.equals(tgl2)               ->", tgl1.equals(tgl2));
console.log("tgl1.equals(tgl3.toPlainDate()) ->", tgl1.equals(tgl3.toPlainDate()));
```

Output:
```text
tgl1 === tgl2                   -> false
tgl1 == tgl2                    -> false
tgl1 < tgl2                     -> TypeError
tgl1.valueOf()                  -> TypeError
compare(tgl1, tgl2)             -> 0
compare(tgl1, tgl3)             -> -1
tgl1.equals(tgl2)               -> true
tgl1.equals(tgl3.toPlainDate()) -> false
```

### code snipet 3

**Sifat *Immutable* pada Objek Temporal**

```javascript
const mulai = Temporal.PlainDate.from("2026-06-01");

// Salah: hasil add() diabaikan sehingga 'mulai' tidak berubah
mulai.add({ months: 2, days: 10 });
console.log("Setelah add() tanpa simpan ->", mulai.toString());

// Benar: simpan objek baru ke variabel lain
const tenggat = mulai.add({ months: 2, days: 10 });
console.log("Tanggal mulai tetap        ->", mulai.toString());
console.log("Tanggal tenggat baru       ->", tenggat.toString());
```

Output:
```text
Setelah add() tanpa simpan -> 2026-06-01
Tanggal mulai tetap        -> 2026-06-01
Tanggal tenggat baru       -> 2026-08-11
```

### code snipet 4

**Jam Terbuang pada `PlainDate` dan Zona Waktu Wajib pada `ZonedDateTime`**

```javascript
const waktuTerpotong = Temporal.PlainDate.from("2026-08-17T09:45:00");
const waktuUtuh = Temporal.PlainDateTime.from("2026-08-17T09:45:00");
console.log("PlainDate (waktu terbuang) ->", waktuTerpotong.toString());
console.log("PlainDateTime (utuh)       ->", waktuUtuh.toString());

try {
  Temporal.ZonedDateTime.from("2026-08-17T09:45:00");
} catch (err) {
  console.log("ZonedDateTime tanpa zona   ->", err.name);
}

const berzona = Temporal.ZonedDateTime.from("2026-08-17T09:45:00+07:00[Asia/Jakarta]");
console.log("ZonedDateTime benar        ->", berzona.toString());
```

Output:
```text
PlainDate (waktu terbuang) -> 2026-08-17
PlainDateTime (utuh)       -> 2026-08-17T09:45:00
ZonedDateTime tanpa zona   -> RangeError
ZonedDateTime benar        -> 2026-08-17T09:45:00+07:00[Asia/Jakarta]
```

### code snipet 5

**Memilih Enam Tipe Temporal Sesuai Peruntukannya**

```javascript
const momenUTC = Temporal.Instant.from("2026-08-17T03:00:00Z");
const hanyaTanggal = Temporal.PlainDate.from("2026-08-17");
const hanyaJam = Temporal.PlainTime.from("10:00:00");
const tanggalJam = Temporal.PlainDateTime.from("2026-08-17T10:00:00");
const waktuJakarta = momenUTC.toZonedDateTimeISO("Asia/Jakarta");
const durasi = Temporal.Duration.from({ hours: 2, minutes: 30 });

console.log("Instant (UTC)      :", momenUTC.toString());
console.log("PlainDate          :", hanyaTanggal.toString());
console.log("PlainTime          :", hanyaJam.toString());
console.log("PlainDateTime      :", tanggalJam.toString());
console.log("ZonedDateTime (WIB):", waktuJakarta.toString());
console.log("Duration           :", durasi.toString());
```

Output:
```text
Instant (UTC)      : 2026-08-17T03:00:00Z
PlainDate          : 2026-08-17
PlainTime          : 10:00:00
PlainDateTime      : 2026-08-17T10:00:00
ZonedDateTime (WIB): 2026-08-17T10:00:00+07:00[Asia/Jakarta]
Duration           : PT2H30M
```

## Security and Privacy

- **Validasi kedaluwarsa token & log audit:** Selalu gunakan `Temporal.Instant` (UTC) untuk pencatatan audit dan pengecekan masa berlaku sesi/token agar kebal terhadap manipulasi zona waktu lokal atau perubahan *Daylight Saving Time (DST)*.
- **Privasi zona waktu pengguna:** Pemanggilan `Temporal.Now.zonedDateTimeISO()` mengungkap zona waktu lokal perangkat pengguna (*fingerprinting surface*); hindari mengirimnya ke pihak ketiga tanpa keperluan fungsional.
- **Penanganan *exception* input eksternal:** Karena `Temporal.*.from()` melempar `RangeError` pada string ISO tidak valid, bungkus pemrosesan masukan pengguna dengan `try...catch`.

## Technical Summary

Berbeda dengan objek legacy `Date`, seluruh objek `Temporal` dirancang *immutable*, eksplisit terhadap zona waktu dan kalender, serta menolak konversi numerik implisit (`valueOf()` melempar `TypeError`). Operasi perbandingan dilakukan melalui `.compare()` dan `.equals()`, sementara transformasi waktu selalu menghasilkan objek baru.

## Spesifications

- **Standar:** TC39 Temporal Proposal / ECMAScript Temporal API (`proposal-temporal`) dan standar format tanggal/waktu ISO 8601 & RFC 9557 (IXDTF untuk ekstensi zona waktu `[Area/Location]`).

## Compability

| Browser / Runtime | Dukungan Temporal API | Keterangan |
| :--- | :--- | :--- |
| Chrome / Edge (V8) | Didukung (rilis modern / flag eksperimental pada versi lama) | Tersedia secara native di versi Chromium modern atau dengan polyfill `@js-temporal/polyfill` |
| Firefox (SpiderMonkey) | 139+ | Dukungan native mulai Firefox 139 |
| Safari (JavaScriptCore) | Dalam implementasi / polyfill | Gunakan `@js-temporal/polyfill` atau `temporal-polyfill` untuk kompatibilitas lintas browser |
| Node.js | 22+ (`--harmony-temporal`) / polyfill | Terverifikasi berjalan pada Node.js 22 dengan flag `--harmony-temporal` |

## Reference

- W3Schools. (n.d.). *JavaScript Temporal Mistakes*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_temporal_mistakes.asp
