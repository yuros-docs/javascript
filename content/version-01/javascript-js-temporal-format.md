---
date: 2026-12-26T07:00:00+07:00
title: "JavaScript Temporal Formats"
group: "JavaScript"
sorts: 290
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to formatting JavaScript Temporal objects using toString, toLocaleString, and Intl.DateTimeFormat."
---

## General
JavaScript Temporal API menyediakan beberapa cara untuk mengubah nilai tanggal dan waktu menjadi string (*serialization*). Metode utama yang digunakan adalah `toString()` untuk format ISO 8601 / RFC 9557, `toLocaleString()` untuk format yang sensitif terhadap lokal/bahasa, dan `Intl.DateTimeFormat()` untuk kontrol format yang lebih detail.

Tipe Temporal yang umum diformat meliputi `PlainDate` (tanggal saja), `PlainTime` (waktu saja), `PlainDateTime` (tanggal dan waktu), serta `ZonedDateTime` (tanggal, waktu, offset, dan zona waktu).

Untuk mengurangi detail satuan waktu, gunakan opsi `smallestUnit`, sedangkan jumlah digit pecahan detik diatur dengan `fractionalSecondDigits`. Perlu dicatat bahwa `Intl.DateTimeFormat()` tidak menerima `ZonedDateTime` secara langsung untuk mencegah konflik zona waktu; gunakan `toLocaleString()` untuk `ZonedDateTime`.

## Attribute
Atribut, metode, dan opsi penting dalam pemformatan Temporal:

- **`toString()`**: Mengembalikan string tanggal/waktu dalam format ISO 8601.
- **`toLocaleString(locales, options)`**: Memformat sesuai lokal bahasa pengguna.
- **`Intl.DateTimeFormat(locales, options)`**: Objek pemformat tanggal/waktu yang dapat dikonfigurasi.
- **`smallestUnit`**: Opsi untuk menentukan satuan terkecil yang ditampilkan (mis. `"minute"`).
- **`fractionalSecondDigits`**: Opsi jumlah digit desimal detik (0–9).
- **`dateStyle` / `timeStyle`**: Gaya bawaan (`"full"`, `"long"`, `"medium"`, `"short"`).
- **`Temporal.PlainDate` / `PlainTime` / `PlainDateTime` / `ZonedDateTime`**: Tipe objek Temporal.

## Example

###  code snipet 1

```javascript
const tanggalLahir = Temporal.PlainDate.from("1998-03-21");
const jamMasuk = Temporal.PlainTime.from("08:45:00");

console.log("Tanggal lahir (ISO): " + tanggalLahir.toString());
console.log("Jam masuk (ISO): " + jamMasuk.toString());
```

Output:

```text
Tanggal lahir (ISO): 1998-03-21
Jam masuk (ISO): 08:45:00
```

###  code snipet 2

```javascript
const waktuRapat = Temporal.PlainDateTime.from("2025-11-04T09:30:45.123");

const formatLengkap = waktuRapat.toString();
const formatTanpaDetik = waktuRapat.toString({ smallestUnit: "minute" });

console.log("Lengkap: " + formatLengkap);
console.log("Tanpa detik: " + formatTanpaDetik);
```

Output:

```text
Lengkap: 2025-11-04T09:30:45.123
Tanpa detik: 2025-11-04T09:30
```

###  code snipet 3

```javascript
const waktuServer = Temporal.ZonedDateTime.from(
  "2025-08-19T17:22:33.456789+07:00[Asia/Jakarta]"
);

console.log("Default: " + waktuServer.toString());
console.log("3 digit: " + waktuServer.toString({ fractionalSecondDigits: 3 }));
```

Output:

```text
Default: 2025-08-19T17:22:33.456789+07:00[Asia/Jakarta]
3 digit: 2025-08-19T17:22:33.456+07:00[Asia/Jakarta]
```

###  code snipet 4

```javascript
const tanggalKunci = Temporal.PlainDate.from("2024-12-01");
const waktuAcara = Temporal.ZonedDateTime.from(
  "2024-12-01T19:00:00+07:00[Asia/Jakarta]"
);

console.log("US: " + tanggalKunci.toLocaleString("en-US"));
console.log("DE: " + tanggalKunci.toLocaleString("de-DE"));
console.log("Acara (ID): " + waktuAcara.toLocaleString("id-ID", {
  dateStyle: "long",
  timeStyle: "short"
}));
```

Output:

```text
US: 12/1/2024
DE: 1.12.2024
Acara (ID): 1 Desember 2024 pukul 19.00
```

###  code snipet 5

```javascript
const jadwalKereta = Temporal.PlainDateTime.from("2025-06-15T06:05:00");

const formatter = new Intl.DateTimeFormat("id-ID", {
  weekday: "long",
  day: "numeric",
  month: "long",
  year: "numeric",
  hour: "2-digit",
  minute: "2-digit",
  hour12: false
});

console.log(formatter.format(jadwalKereta));
```

Output:

```text
Minggu, 15 Juni 2025 pukul 06.05
```

## Security and Privacy
- **Bocoran Zona Waktu/Kehadiran**: Menampilkan zona waktu presisi tinggi kepada pengguna publik dapat membocorkan lokasi atau pola aktivitas.
- **Konsistensi Audit Log**: Untuk pencatatan keamanan, gunakan format ISO 8601 UTC (`toString()`) agar tidak ambigu terhadap lokal pengguna.

## Technical Summary
- `ZonedDateTime.toString()` menyertakan offset dan nama IANA time zone dalam tanda kurung siku.
- `Intl.DateTimeFormat.format()` hanya menerima `PlainDate`, `PlainTime`, `PlainDateTime`, atau objek `Date`, bukan `ZonedDateTime`.
- `toLocaleString()` bergantung pada implementasi Internationalization API (ICU) di browser/lingkungan runtime.
- `smallestUnit` memotong satuan yang lebih kecil tanpa pembulatan otomatis kecuali dikonfigurasi.

## Spesifications
- **Spesifikasi**: ECMAScript Temporal Proposal (Stage 3/4) dan ECMA-402 Internationalization API.
- **Format ISO**: ISO 8601 / RFC 9557.
- **Dukungan Runtime**: Bergantung pada engine JavaScript (polyfill `@js-temporal/polyfill` tersedia untuk lingkungan lama).

## Compability

| Metode / Tipe | Temporal API | `Date` Klasik (ES1) | `Intl.DateTimeFormat` | Catatan |
|---|---|---|---|---|
| Tanggal saja (`PlainDate`) | Ya | Tidak (harus ekstrak manual) | Ya | Temporal memisahkan tanggal & waktu. |
| Zona waktu (`ZonedDateTime`) | Ya | Tidak (hanya lokal/UTC) | Tidak langsung | Gunakan `ZonedDateTime.toLocaleString()`. |
| Format ISO (`toString`) | Ya | `toISOString()` (UTC) | Tidak | Temporal lebih kaya tipe. |
| Lokalisasi bahasa | `toLocaleString` | `toLocaleString` | Ya | Keduanya memakai ICU/ECMA-402. |
| Dukungan Browser | Bertahap / butuh polyfill | Didukung penuh | Didukung penuh | Cek ketersediaan `globalThis.Temporal`. |

## Reference

- W3Schools. (n.d.). *JavaScript temporal display formats*. W3Schools. https://www.w3schools.com/js/js_temporal_formats.asp
