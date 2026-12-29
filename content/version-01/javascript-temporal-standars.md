---
date: 2026-12-27T00:59:00+07:00
title: "Temporal Standards"
group: "javascript"
sorts: 215
terms: "programming"
owner: Aylaffaiqa
description: "Terjemahan materi Temporal Standards di JavaScript beserta lima contoh penerapan kode dan output-nya."
---

## General

**Temporal Standards** merangkum standar internasional yang melandasi API `Temporal` di JavaScript untuk tanggal, waktu, durasi, dan kalender—mulai dari ISO 8601, RFC 3339, RFC 9557, dan RFC 5545 hingga sistem kalender berbasis Unicode CLDR melalui `Intl`.

## Attribute

- **Judul Halaman:** Temporal Standards
- **Bahasa Pemrograman:** JavaScript
- **Topik Utama:** ISO 8601, RFC 3339, RFC 9557, RFC 5545 (iCalendar), durasi `±P...`, kalender CLDR / `Intl`
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Memformat tanggal ke standar ISO 8601 / RFC 3339 dalam UTC:

```javascript
const dt = new Date("2026-05-17T14:30:00+07:00");
console.log(dt.toISOString());
```

**Output**

```text
2026-05-17T07:30:00.000Z
```

### code snipet 2

Membandingkan string tanggal ISO 8601 secara alfabetis:

```javascript
const jadwal = ["2026-12-31", "2026-01-15", "2026-05-17"];
console.log([...jadwal].sort());
```

**Output**

```text
[ '2026-01-15', '2026-05-17', '2026-12-31' ]
```

### code snipet 3

Mengurai komponen durasi ISO 8601:

```javascript
const durasi = "P1Y2M3DT4H5M6S";
const cocok = durasi.match(/^P(?:(\d+)Y)?(?:(\d+)M)?(?:(\d+)D)?(?:T(?:(\d+)H)?(?:(\d+)M)?(?:(\d+)S)?)?$/);
console.log({ tahun: cocok[1], bulan: cocok[2], jam: cocok[4] });
```

**Output**

```text
{ tahun: '1', bulan: '2', jam: '4' }
```

### code snipet 4

Mengekstrak zona IANA dan kalender dari format RFC 9557:

```javascript
const stempel = "2026-05-17T14:30:00+09:00[Asia/Tokyo][u-ca=japanese]";
const zona = stempel.match(/\[([^\]]+)\]/)?.[1];
const kalender = stempel.match(/\[u-ca=([^\]]+)\]/)?.[1];
console.log({ zona, kalender });
```

**Output**

```text
{ zona: 'Asia/Tokyo', kalender: 'japanese' }
```

### code snipet 5

Memformat tanggal dengan kalender non-ISO menggunakan `Intl.DateTimeFormat`:

```javascript
const tgl = new Date("2026-05-17T00:00:00Z");
const fmt = new Intl.DateTimeFormat("en-US-u-ca-islamic-umalqura", {
  timeZone: "UTC",
  year: "numeric",
  month: "short",
  day: "numeric"
});
console.log(fmt.format(tgl));
```

**Output**

```text
Dhuʻl-Q. 30, 1447 AH
```

## Security and Privacy

Parsing string tanggal/waktu yang tidak tervalidasi pada API atau berkas kalender dapat memicu *rejection* atau salah penjadwalan lintas zona waktu. Selalu gunakan zona waktu eksplisit (seperti UTC atau zona IANA) untuk penyimpanan dan audit log.

## Technical Summary

Urutan besar-ke-kecil pada ISO 8601 memungkinkan pengurutan leksikografis yang konsisten. RFC 9557 memperluas RFC 3339 dengan metadata zona geografis dan kalender agar aturan DST serta sistem penanggalan non-Gregorian dapat direpresentasikan secara deterministik.

## Spesifications

* **Tanggal/Waktu:** ISO 8601, RFC 3339, RFC 9557
* **Durasi:** ISO 8601 (`±P...`, pemisah waktu `T`)
* **Pertukaran Kalender:** RFC 5545 (iCalendar)
* **Kalender Bawaan & Ekstensi:** `iso8601`, `gregory`, `islamic-umalqura`, `japanese`, `hebrew`, `persian`, dll.

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| `Intl.DateTimeFormat` (Browser & Runtime Modern) | Penuh | Mendukung kalender Unicode CLDR dan zona IANA |
| `Date` (ES5+) | Tinggi | Mendukung serialisasi ISO 8601 UTC (`toISOString()`) |
| `Temporal` API | Parsial–Tinggi | Bergantung pada dukungan *engine* atau *polyfill* di lingkungan target |

## Reference

* IETF. (2024). *RFC 9557: Date and Time on the Internet: Timestamps with Additional Information*. https://www.rfc-editor.org/rfc/rfc9557.html
* ISO. (2019). *ISO 8601: Date and time*. https://www.iso.org/iso-8601-date-and-time-format.html
* TC39. (2025). *Temporal documentation*. https://tc39.es/proposal-temporal/docs/
