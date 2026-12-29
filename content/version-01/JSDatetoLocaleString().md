---
date: 2026-12-29T09:00:00+07:00
title: "JavaScript Date toLocaleString()"
group: "javascript"
sorts: 17
terms: "progaming"
owner: Mutiara Rengganis
description: "Penjelasan fitur JavaScript Date toLocaleString beserta contoh kode dan output-nya"
---

## General

`toLocaleString()` adalah method milik objek `Date` yang mengubah tanggal dan waktu menjadi teks sesuai kebiasaan penulisan suatu bahasa atau wilayah (*locale*). Jika locale tidak disebutkan, pengaturan bawaan lingkungan yang menjalankan kode yang dipakai, sehingga hasilnya bisa berbeda antarperangkat.

Sintaks:

```javascript
date.toLocaleString(locales, options)
```

Nilai baliknya berupa *string*. Method ini tidak mengubah objek `Date` aslinya.

Rust tidak memiliki method bawaan yang setara. Contoh Rust di bawah memakai crate `chrono` (format tanggal dan locale) serta `chrono-tz` (zona waktu). Di Rust, pola format umumnya ditulis sendiri, jadi outputnya tidak selalu sama persis dengan JavaScript.

## Attribute

| Parameter | Wajib | Keterangan |
|---|---|---|
| `locales` | Tidak | Kode bahasa/wilayah, misalnya `"id-ID"` atau `"en-US"`. Bisa juga berupa array sebagai cadangan. |
| `options` | Tidak | Objek untuk mengatur bentuk hasil. |

| Properti `options` | Contoh nilai | Fungsi |
|---|---|---|
| `weekday` | `"long"`, `"short"`, `"narrow"` | Nama hari |
| `year` | `"numeric"`, `"2-digit"` | Tahun |
| `month` | `"numeric"`, `"2-digit"`, `"long"`, `"short"`, `"narrow"` | Bulan |
| `day` | `"numeric"`, `"2-digit"` | Tanggal |
| `hour`, `minute`, `second` | `"numeric"`, `"2-digit"` | Jam, menit, detik |
| `hour12` | `true`, `false` | Format 12 atau 24 jam |
| `timeZone` | `"Asia/Jakarta"`, `"UTC"` | Zona waktu yang ditampilkan |
| `timeZoneName` | `"long"`, `"short"` | Nama zona waktu |

## Example

Semua contoh memakai waktu yang sama: **24 Desember 2026, 09:00 WIB**. JavaScript dijalankan dengan Node.js 22.24.0 (`TZ=Asia/Jakarta`, `LANG=en_US.UTF-8`). Rust dijalankan dengan rustc 1.75.0.

`Cargo.toml` untuk contoh Rust:

```toml
[dependencies]
chrono = { version = "=0.4.38", features = ["unstable-locales"] }
chrono-tz = "=0.9.0"
```

###  code snipet 1

**Pemakaian dasar** tanpa parameter.

JavaScript:

```javascript
const d = new Date("2026-12-24T09:00:00+07:00");
console.log(d.toLocaleString());
```

Output:

```text
12/24/2026, 9:00:00 AM
```

Rust:

```rust
use chrono::{DateTime, FixedOffset};

fn main() {
    let d: DateTime<FixedOffset> =
        DateTime::parse_from_rfc3339("2026-12-24T09:00:00+07:00").unwrap();
    println!("{}", d.format("%d/%m/%Y, %H:%M:%S"));
}
```

Output:

```text
24/12/2026, 09:00:00
```

###  code snipet 2

**Parameter `locales`**: satu waktu ditampilkan dengan gaya beberapa wilayah.

JavaScript:

```javascript
const d = new Date("2026-12-24T09:00:00+07:00");
for (const locale of ["en-US", "en-GB", "id-ID", "de-DE"]) {
  console.log(`${locale}: ${d.toLocaleString(locale)}`);
}
```

Output:

```text
en-US: 12/24/2026, 9:00:00 AM
en-GB: 24/12/2026, 09:00:00
id-ID: 24/12/2026, 09.00.00
de-DE: 24.12.2026, 09:00:00
```

Rust:

```rust
use chrono::{DateTime, FixedOffset, Locale};

fn main() {
    let d: DateTime<FixedOffset> =
        DateTime::parse_from_rfc3339("2026-12-24T09:00:00+07:00").unwrap();
    for locale in [Locale::en_US, Locale::en_GB, Locale::id_ID, Locale::de_DE] {
        println!("{:?}: {}", locale, d.format_localized("%x %X", locale));
    }
}
```

Output:

```text
en_US: 12/24/2026 09:00:00 AM
en_GB: 24/12/26 09:00:00
id_ID: 24/12/26 09:00:00
de_DE: 24.12.2026 09:00:00
```

###  code snipet 3

**Parameter `options`**: menampilkan nama hari dan bulan secara lengkap.

JavaScript:

```javascript
const d = new Date("2026-12-24T09:00:00+07:00");
const options = { weekday: "long", year: "numeric", month: "long", day: "numeric" };
console.log(d.toLocaleString("id-ID", options));
```

Output:

```text
Kamis, 24 Desember 2026
```

Rust:

```rust
use chrono::{DateTime, FixedOffset, Locale};

fn main() {
    let d: DateTime<FixedOffset> =
        DateTime::parse_from_rfc3339("2026-12-24T09:00:00+07:00").unwrap();
    println!("{}", d.format_localized("%A, %-d %B %Y", Locale::id_ID));
}
```

Output:

```text
Kamis, 24 Desember 2026
```

###  code snipet 4

**Opsi `timeZone`**: satu momen dilihat dari beberapa zona waktu.

JavaScript:

```javascript
const d = new Date("2026-12-24T09:00:00+07:00");
for (const timeZone of ["Asia/Jakarta", "Asia/Tokyo", "America/New_York"]) {
  console.log(`${timeZone}: ${d.toLocaleString("en-GB", { timeZone })}`);
}
```

Output:

```text
Asia/Jakarta: 24/12/2026, 09:00:00
Asia/Tokyo: 24/12/2026, 11:00:00
America/New_York: 23/12/2026, 21:00:00
```

Rust:

```rust
use chrono::{DateTime, FixedOffset};
use chrono_tz::Tz;

fn main() {
    let d: DateTime<FixedOffset> =
        DateTime::parse_from_rfc3339("2026-12-24T09:00:00+07:00").unwrap();
    for zone in ["Asia/Jakarta", "Asia/Tokyo", "America/New_York"] {
        let tz: Tz = zone.parse().unwrap();
        println!("{}: {}", zone, d.with_timezone(&tz).format("%d/%m/%Y, %H:%M:%S"));
    }
}
```

Output:

```text
Asia/Jakarta: 24/12/2026, 09:00:00
Asia/Tokyo: 24/12/2026, 11:00:00
America/New_York: 23/12/2026, 21:00:00
```

###  code snipet 5

**Format dua digit, nama zona waktu, dan input tidak valid.**

JavaScript:

```javascript
const d = new Date("2026-12-24T09:00:00+07:00");
console.log(d.toLocaleString("en-GB", {
  timeZone: "Asia/Jakarta",
  day: "2-digit", month: "2-digit", year: "numeric",
  hour: "2-digit", minute: "2-digit", second: "2-digit",
  hour12: false, timeZoneName: "short",
}));
console.log(new Date("bukan tanggal").toLocaleString());
```

Output:

```text
24/12/2026, 09:00:00 GMT+7
Invalid Date
```

Rust:

```rust
use chrono::{DateTime, FixedOffset};
use chrono_tz::Asia::Jakarta;

fn main() {
    let d: DateTime<FixedOffset> =
        DateTime::parse_from_rfc3339("2026-12-24T09:00:00+07:00").unwrap();
    println!("{}", d.with_timezone(&Jakarta).format("%d/%m/%Y, %H:%M:%S %Z"));

    match DateTime::parse_from_rfc3339("bukan tanggal") {
        Ok(t) => println!("{t}"),
        Err(e) => println!("Error: {e}"),
    }
}
```

Output:

```text
24/12/2026, 09:00:00 WIB
Error: input contains invalid characters
```

## Security and Privacy

- **Sidik jari perangkat:** locale dan zona waktu bawaan bisa membantu mengenali pengguna. Kirim ke server hanya jika memang diperlukan.
- **Validasi input:** periksa tanggal dengan `Number.isNaN(d.getTime())` di JavaScript, atau tangani `Result` di Rust.
- **Penyimpanan dan pertukaran data:** jangan memakai hasil `toLocaleString()`, karena bentuknya bisa berbeda antarlingkungan. Gunakan `toISOString()` (ISO 8601).

## Technical Summary

- Pada lingkungan yang mendukung `Intl`, hasilnya setara dengan `new Intl.DateTimeFormat(locales, options).format(date)`, dengan bawaan menampilkan tanggal dan waktu.
- Untuk memformat banyak tanggal, buat satu objek `Intl.DateTimeFormat` lalu gunakan berulang agar lebih efisien.
- Tanggal tidak valid menghasilkan string `"Invalid Date"`, bukan *exception*.
- Nama zona waktu atau nilai opsi yang tidak valid dapat memicu `RangeError`.
- Method terkait: `toLocaleDateString()` (tanggal saja) dan `toLocaleTimeString()` (waktu saja).

## Spesifications

| Teknologi | Spesifikasi |
|---|---|
| `Date.prototype.toLocaleString` | ECMAScript (ECMA-262), tersedia sejak edisi 1 |
| Parameter `locales` dan `options` | ECMAScript Internationalization API (ECMA-402) |
| Kode locale | BCP 47 |
| Nama zona waktu | IANA Time Zone Database |

## Compability

Versi minimum berikut perlu dicek ulang pada tabel kompatibilitas MDN sebelum dipakai sebagai acuan resmi.

| Lingkungan | Method dasar | `locales` dan `options` |
|---|---|---|
| Chrome | 1 | 24 |
| Edge | 12 | 12 |
| Firefox | 1 | 29 |
| Safari | 1 | 10 |
| Opera | 5 | 15 |
| Internet Explorer | 5.5 | 11 |
| Node.js | 0.10 | 13 (data locale lengkap secara bawaan) |

## Reference

- Ecma International. (n.d.). *ECMAScript internationalization API specification (ECMA-402)*. https://tc39.es/ecma402/
- Mozilla. (n.d.). *Date.prototype.toLocaleString()*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleString
- Refsnes Data. (n.d.). *JavaScript Date toLocaleString() method*. W3Schools. https://www.w3schools.com/jsref/jsref_tolocalestring.asp
- The Chrono Project. (n.d.). *chrono* [Computer software documentation]. Docs.rs. https://docs.rs/chrono/
