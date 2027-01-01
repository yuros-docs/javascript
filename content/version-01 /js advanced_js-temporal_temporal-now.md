---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Temporal Now"
group: "javaScript temporal now"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan Temporal.Now beserta contohnya."
---

## General

`Temporal.Now` adalah namespace object yang berisi method untuk mengambil waktu saat ini dalam berbagai format, dengan ketelitian sampai nanodetik. Sifatnya static, jadi tidak dibuat dengan `new`. Cara ini menjadi alternatif modern dari `Date.now()`.

Output contoh bergantung pada waktu saat dijalankan. Di sini dianggap dijalankan 27 Desember 2026 pukul 14.30 di Jakarta, kecuali code snipet 1 yang dianggap dijalankan 25 Desember 2026.

## Attribute

| Method | Hasil |
| --- | --- |
| `instant()` | titik waktu pasti dalam UTC |
| `plainDateISO()` | tanggal saja |
| `plainTimeISO()` | waktu saja |
| `plainDateTimeISO()` | tanggal dan waktu tanpa zona waktu |
| `zonedDateTimeISO()` | tanggal dan waktu dengan zona waktu |
| `timeZoneId()` | nama zona waktu perangkat |

## Example

###  code 1

Hitung Mundur Tahun Baru

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
  const today = Temporal.Now.plainDateISO();
  const newYear = Temporal.PlainDate.from({ year: today.year + 1, month: 1, day: 1 });
  const { days } = today.until(newYear, { largestUnit: "day" });

  document.getElementById("demo").textContent = `${days} hari lagi menuju ${newYear.year}`;
</script>

</body>
</html>
```

Output:

```
7 hari lagi menuju 2027
```

###  code 2

Tanggal Hari Ini

```html
<p id="demo"></p>

<script>
  const hariIni = Temporal.Now.plainDateISO();
  document.getElementById("demo").textContent = hariIni.toString();
</script>
```

Output:

```
2026-12-27
```

###  code 3

Jam Sekarang

```html
<p id="demo"></p>

<script>
  const waktu = Temporal.Now.plainTimeISO();
  const menit = String(waktu.minute).padStart(2, "0");
  document.getElementById("demo").textContent = "Pukul " + waktu.hour + "." + menit;
</script>
```

Output:

```
Pukul 14.30
```

###  code 4

Zona Waktu

```html
<p id="demo"></p>

<script>
  document.getElementById("demo").textContent = Temporal.Now.timeZoneId();
</script>
```

Output:

```
Asia/Jakarta
```

###  code 5

Sisa Hari Pengumpulan

```html
<p id="demo"></p>

<script>
  const hariIni = Temporal.Now.plainDateISO();
  const deadline = Temporal.PlainDate.from("2026-12-30");
  const sisa = hariIni.until(deadline, { largestUnit: "day" }).days;
  document.getElementById("demo").textContent = "Sisa " + sisa + " hari";
</script>
```

Output:

```
Sisa 3 hari
```

## Security and Privacy

- Zona waktu bisa memberi petunjuk lokasi pengguna, jadi jangan dikumpulkan kalau tidak perlu.
- Jam perangkat bisa diubah, jadi batas waktu penting dicek di server.

## Technical Summary
Object Temporal bersifat immutable, artinya operasi seperti penambahan menghasilkan object baru.

## Spesifications

Temporal adalah bagian dari standar ECMAScript.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Chrome dan Edge 144 ke atas | didukung |
| Firefox 139 ke atas | didukung |
| Safari | belum didukung penuh |
| Browser lama | perlu polyfill |

## Reference

- Mozilla. (n.d.). Temporal.Now. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal/Now
- W3Schools. (n.d.). JavaScript Temporal Now. https://www.w3schools.com/js/js_temporal_now.asp
