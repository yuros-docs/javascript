---
date: 2026-12-28T21:33:34+07:00
title: "Migrasi dari Date ke Temporal di JavaScript"
group: "JavaScript"
sorts: 293
terms: "programing"
owner: hasan sabiq
description: "Regarding the guide for migrating date and time code from the legacy Date object to the Temporal API in JavaScript."
---

## General

Panduan **Migrasi ke Temporal** membahas cara berpindah secara bwrtahap dari objek `Date` klasik di JavaScript ke **Temporal API** yang lebih modern, jelas, dan minim *bug*.

Objek `Date` bawaan lama sering menyulitkan pwngembang karena beberapa alasan:
* Indeks bulan dimulai dari `0` (Januari = `0`), sehingga mudah memicu kesalahan hitung.
* Bersifat *mutable* (dapat diubah langsung), sehingga nilai tanggal bisa berubah tanpa disengaja saat dipanggil ke fungsi lain.
* Penanganan zona waktu (*time zone*) dan *Daylight Saving Time* (DST) sering membingungkan.

Dengan **Temporal API**, proses migrasi tidakharus dilakukan sekaligus. Kita bisa mengonversi objek `Date` ke objek `Temporal` pada batas tertentu (misalnya saat pemrosesan data atau tampilan), lalu mengganti logika perhitungannya sedikit demi sedikit.

## Attribute

Berikut adalah atribut, kelas, dan metode utama yang sering dipakai saat migrasi dari `Date` ke `Temporal`:

* **`Date.now()` / `Temporal.Now.instant()`**: Mengambil cap waktu sat ini sebagai titik referensi waktu.
* **`Temporal.Now.plainDateISO()`**: Mengambil tanggal kalender lokal saat ini tanpa jam maupun zona waktu.
* **`Temporal.Now.zonedDateTimeISO()`**: Mengambil tanggal, waktu, dan zona waktu saat ini.
* **`Temporal.Instant.fromEpochMilliseconds()`**: Mengonversi *epoch milliseconds* (yang biasadipakai `Date`) ke objek `Temporal.Instant`.
* **`toTemporalInstant()`**: Metode pada `Date` (melalui polyfill/standar terkait) untuk menjembatani ke `Temporal.Instant`.
* **`toPlainDate()` / `toPlainTime()`**: Memisahkan komponen tanggal atau waktu agar lebih aman diolah.

## Example

Berikut adalah 5 contoh kode JavaScript sederhana yang berbeda untuk menggambarkan proses mugrasi dari `Date` ke `Temporal`:

### code snipet 1

Mengambil tanggal hari ini: perbandingan gaya `Date` lama dan `Temporal` baru.

```javascript
// Gaya lama (bulan 0-indexed)
const lama = new Date();
console.log("Lama:", lama.getFullYear(), lama.getMonth() + 1, lama.getDate());

// Gaya baru (lebih eksplisit)
const baru = Temporal.Now.plainDateISO();
console.log("Baru:", baru.year, baru.month, baru.day);
```

### code snipet 2

Meng onversi *timestamp* milidetik dari `Date` menjadi `Temporal.Instant`.

```javascript
const epochMs = Date.now();
const instan = Temporal.Instant.fromEpochMilliseconds(epochMs);

console.log("Epoch (ms):", epochMs);
console.log("Instant ISO:", instan.toString());
```

### code snipet 3

Menambah 7 hari pada tanggal secara aman tanpa memutasi variabel awal.

```javascript
const mulai = Temporal.PlainDate.from("2026-12-24");
const tenggat = mulai.add({ days: 7 });

console.log("Mulai:", mulai.toString());     // 2026-12-24
console.log("Tenggat:", tenggat.toString()); // 2026-12-31
```

### code snipet 4

Memformat jam dan menit dari `Temporal.PlainTime` untuk tampilan  antarmuka.

```javascript
const jamRapat = Temporal.PlainTime.from({ hour: 9, minute: 30 });
const labelJam = `${String(jamRapat.hour).padStart(2, "0")}:${String(jamRapat.minute).padStart(2, "0")}`;

console.log("Jadwal rapat:", labelJam); // 09:30
```

### code snipet 5

Fungsi pembantu (*helper*) sederhana untuk migrasi bertaha dari `Date` ke format ISO tanggal.

```javascript
function keTanggalISO(dateObj) {
  const instant = Temporal.Instant.fromEpochMilliseconds(dateObj.getTime());
  return instant.toZonedDateTimeISO("Asia/Jakarta").toPlainDate().toString();
}

const sampleDate = new Date("2026-12-28T16:00:00Z");
console.log("Tanggal WIB:", keTanggalISO(sampleDate));
```

## Security and Privacy

Dalam proses migrasi sistem tanggal dan waktu, perhatikan hal-hal berikut:

* **Konsistensi Zona Waktu pada Audit Log:** Kesalahan konversi antara UTC dan waktu lokal saat migrasi dapat mengacaukanurutan log keamanan atau validasi masa berlaku token.
* **Validasi Format Masukan:** Saat menerima string tanggal dari pengguna atau API lama, tangani kesalahan *parsing* menggunakan `try...catch` agar aplikasi tidak berhenti mendadak.
* **Imutabilitas Data:** Sifat *immutable* pada `Temporal` membantu mencegah perubahantimestamp secara diam-diam pada objek yang dipakai bersama.

## Technical Summary

Secara teknis, migrasi dari `Date` ke `Temporal` memisahkan konsep **titik waktu absolut** (`Temporal.Instant`), **kalender lokal tanpa zona waktut** (`Temporal.PlainDate`, `Temporal.PlainTime`), **waktu berzona** (`Temporal.ZonedDateTime`), dan **durasi** (`Temporal.Duration`). Pendekatan *adapter* di batas modul memungkinkan kode lama dan baru berdampingan selama masa transisi.

## Spesifications

* **Bahasa:** JavaScript (ECMAScript)
* **Topik:** Migrasi `Date` ke `Temporal API`
* **Kompatibilitas Mundur:** `Date` tetap didukung untuk *backward compatibility*
* **Sifat Objek Temporal:** *Immutable*
* **Standar:** TC39 Temporal API

## Compability

Berikut adalah tabel kompatibilitas pendekatan migrasi Temporal pada berbagai lingkungan JavaScript:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Bertahap / Polyfill | Didukung pda versi modern atau melalui polyfill seperti `@js-temporal/polyfill`. |
| **Mozilla Firefox** | Bertahap / Polyfill | Dapat digunakan secara bertahap dengan dukungaan native terbaru atau polyfill. |
| **Apple Safari** | Polyfill Direkomendasikan | Gunakan polyfill lintas browser untuk menjaga konsistensi rilis. |
| **Node.js / Deno / Bun** | Didukung via Polyfill / Eksperimental | Cocok untuk migrasi bertahap di backend menggunakan polyfill standar. |

## Reference

- W3Schools. (n.d.). *JavaScript temporal migrate*. W3Schools. https://www.w3schools.com/js/js_temporal_migrate.asp
