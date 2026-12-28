---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Date Formats"
group: "JavaScript Date Formats"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan format tanggal di JavaScript beserta contoh penggunaannya."
---

## General

Secara umum ada 3 jenis format input tanggal di JavaScript, yaitu ISO date, short date, dan long date. Format yang paling disarankan adalah ISO 8601 (YYYY-MM-DD) karena aturannya jelas. Format lain bisa dibaca berbeda oleh tiap browser.

Apa pun format inputnya, secara default JavaScript menampilkan tanggal dalam bentuk teks lengkap berisi hari, tanggal, jam, dan zona waktu.

## Attribute

| Bagian | Keterangan |
| --- | --- |
| ISO date | contoh "2015-03-25" |
| Short date | contoh "03/25/2015" |
| Long date | contoh "Mar 25 2015" atau "25 Mar 2015" |
| `getDate()` | mengambil tanggal |
| `getMonth()` | mengambil bulan, dimulai dari 0 |
| `getFullYear()` | mengambil tahun |
| `toLocaleDateString()` | menampilkan tanggal sesuai bahasa atau wilayah |
| `toString()` | menampilkan tanggal dalam teks lengkap |

## Example

### code snipet 1

Jadwal Pengumpulan Tugas

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
  const deadline = new Date("2026-12-28T23:59:00");

  const text = deadline.toLocaleDateString("id-ID", {
    weekday: "long",
    day: "numeric",
    month: "long",
    year: "numeric"
  });

  document.getElementById("demo").textContent = `Deadline: ${text}`;
</script>

</body>
</html>
```

Output:

```
Deadline: Senin, 28 Desember 2026
```

### code snipet 2

Menulis Ulang Tanggal Kemerdekaan

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
  const merdeka = new Date("08/17/1945");

  const hari = merdeka.getDate();
  const bulan = merdeka.getMonth() + 1; // bulan dimulai dari 0
  const tahun = merdeka.getFullYear();

  document.getElementById("demo").textContent = hari + "-" + bulan + "-" + tahun;
</script>

</body>
</html>
```

Output:

```
17-8-1945
```

### code snipet 3

Tanggal Acara Kelas

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
  const acara = new Date("Aug 17 2027");

  document.getElementById("demo").textContent = "Lomba kelas: " + acara.toLocaleDateString("id-ID", {
    day: "numeric",
    month: "long",
    year: "numeric"
  });
</script>

</body>
</html>
```

Output:

```
Lomba kelas: 17 Agustus 2027
```

### code snipet 4

Hitung Sisa Hari

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
  const hariIni = new Date("2026-12-25");
  const deadline = new Date("2026-12-28");

  // selisihnya dalam milidetik, jadi dibagi dulu
  const sisa = (deadline - hariIni) / (1000 * 60 * 60 * 24);

  document.getElementById("demo").textContent = "Sisa " + sisa + " hari lagi";
</script>

</body>
</html>
```

Output:

```
Sisa 3 hari lagi
```

### code snipet 5

Tampilan Default Tanggal

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
  const tahunBaru = new Date("2027-01-01T07:00:00");

  document.getElementById("demo").textContent = tahunBaru.toString();
</script>

</body>
</html>
```

Output:

```
Fri Jan 01 2027 07:00:00 GMT+0700 (Western Indonesia Time)
```

Catatan: teks zona waktu pada code snipet 5 bisa berbeda tergantung pengaturan perangkat.

## Security and Privacy

- Tanggal dari pengguna perlu dicek dulu, karena teks yang salah menghasilkan `Invalid Date`.
- Jam di perangkat pengguna bisa diubah, jadi batas waktu penting sebaiknya dicek di server.
- Tanggal lahir termasuk data pribadi, jadi kumpulkan hanya kalau memang perlu.
- Untuk menampilkan teks ke halaman, `textContent` lebih aman daripada `innerHTML`.

## Technical Summary

Objek `Date` menyimpan waktu sebagai jumlah milidetik sejak 1 Januari 1970 UTC, sehingga dua tanggal bisa dikurangkan. Teks ISO yang hanya berisi tanggal dibaca sebagai UTC, sedangkan teks dengan jam tanpa zona waktu dibaca sebagai waktu lokal.

## Spesifications

`Date` didefinisikan dalam standar ECMAScript (ECMA-262). Format teks tanggalnya adalah bentuk sederhana yang berdasar pada ISO 8601.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Browser modern | mendukung `Date` dan format ISO |
| Node.js | mendukung `Date`, dukungan locale `id-ID` lengkap secara bawaan sejak versi 13 |
| Format short date dan long date | hasil pembacaannya bisa berbeda antar browser |

## Reference

- Ecma International. (n.d.). ECMAScript language specification (ECMA-262). https://tc39.es/ecma262/
- Mozilla. (n.d.). Date. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date
- W3Schools. (n.d.). JavaScript date formats. https://www.w3schools.com/js/js_date_formats.asp
