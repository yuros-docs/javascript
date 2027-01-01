---
date: 2026-12-29T09:00:00+07:00
title: "Temporal PlainDateTime"
group: "JS"
sorts: 297
terms: "programming"
owner: 
- "Bella Safana Azzahra"
description: "An overview of JavaScript Temporal.PlainDateTime, including its features, properties, methods, date and time manipulation, and browser compatibility."
---

## General

`Temporal.PlainDateTime` merupakan salah satu objek dalam JavaScript Temporal API yang digunakan untuk menyimpan informasi tanggal dan waktu secara bersamaan tanpa menyertakan zona waktu. Objek ini menggabungkan tanggal kalender dan waktu sehari-hari, seperti tahun, bulan, hari, jam, menit, dan detik.

Contohnya adalah `2026-05-17T14:30:00`, yang menunjukkan tanggal 17 Mei 2026 pukul 14.30. Huruf `T` digunakan sebagai pemisah antara bagian tanggal dan waktu.

Berbeda dengan objek `Date` pada JavaScript, `Temporal.PlainDateTime` dirancang agar pengelolaan tanggal dan waktu lebih jelas serta mudah dilakukan. Objek ini cocok digunakan untuk kebutuhan yang tidak memerlukan informasi zona waktu, seperti jadwal kegiatan, janji temu, dan formulir yang meminta tanggal serta jam.

Temporal.PlainDateTime dapat dibuat menggunakan beberapa cara, yaitu melalui constructor `new Temporal.PlainDateTime()`, metode `Temporal.PlainDateTime.from()`, atau mengambil tanggal dan waktu lokal melalui `Temporal.Now.plainDateTimeISO()`.

Selain membuat objek tanggal dan waktu, JavaScript juga menyediakan metode untuk menambah, mengurangi, membandingkan, dan mengubah bagian tertentu dari tanggal maupun waktu tersebut.

## Attribute

`Temporal.PlainDateTime` memiliki beberapa atribut atau properti yang digunakan untuk memperoleh informasi tanggal dan waktu.

Beberapa properti utamanya adalah:

1. **year:** Mengambil informasi tahun.
2. **month:** Mengambil nomor bulan, mulai dari 1 sampai 12.
3. **day:** Mengambil tanggal dalam satu bulan, mulai dari 1 sampai 31.
4. **hour:** Mengambil informasi jam, mulai dari 0 sampai 23.
5. **minute:** Mengambil informasi menit, mulai dari 0 sampai 59.
6. **second:** Mengambil informasi detik, mulai dari 0 sampai 59.
7. **millisecond:** Mengambil nilai milidetik.
8. **microsecond:** Mengambil nilai mikrodetik.
9. **nanosecond:** Mengambil nilai nanodetik.
10. **dayOfWeek:** Menampilkan nomor hari dalam satu minggu, dengan Senin bernilai 1.
11. **dayOfYear:** Menampilkan urutan hari dalam satu tahun.
12. **daysInMonth:** Menampilkan jumlah hari dalam bulan tersebut.
13. **daysInYear:** Menampilkan jumlah hari dalam satu tahun.
14. **inLeapYear:** Menunjukkan apakah tahun termasuk tahun kabisat.
15. **calendarId:** Menampilkan identitas sistem kalender yang digunakan.

Selain properti, terdapat beberapa metode yang dapat digunakan untuk mengolah objek `Temporal.PlainDateTime`, yaitu:

- **from():** Membuat objek PlainDateTime berdasarkan string atau objek tanggal dan waktu.
- **add():** Menambahkan durasi waktu ke objek.
- **subtract():** Mengurangi durasi waktu dari objek.
- **equals():** Memeriksa apakah dua objek memiliki tanggal dan waktu yang sama.
- **compare():** Membandingkan dua objek tanggal dan waktu.
- **with():** Menghasilkan objek baru dengan bagian tanggal atau waktu yang telah diubah.
- **toString():** Mengubah objek menjadi representasi string.
- **toLocaleString():** Menampilkan tanggal dan waktu sesuai format bahasa atau wilayah tertentu.

## Example

### code snipet 1 – Membuat PlainDateTime dari String

Contoh pertama menunjukkan cara membuat objek `Temporal.PlainDateTime` menggunakan metode `from()`. Data tanggal dan waktu dimasukkan dalam format ISO 8601.

**Code:**

```javascript
const dateTime = Temporal.PlainDateTime.from("2026-05-17T14:30:00");

console.log(dateTime.toString());
```

**Output:**

```text
2026-05-17T14:30:00
```

**Penjelasan:**

Metode `Temporal.PlainDateTime.from()` digunakan untuk membuat objek berdasarkan string tanggal dan waktu. Nilai tersebut kemudian ditampilkan menggunakan metode `toString()`. Huruf `T` memisahkan bagian tanggal dengan waktu.

### code snipet 2 – Membuat PlainDateTime Menggunakan Constructor

Objek `Temporal.PlainDateTime` juga dapat dibuat menggunakan constructor dengan memasukkan nilai tahun, bulan, hari, jam, dan menit secara langsung.

**Code:**

```javascript
const jadwal = new Temporal.PlainDateTime(2026, 5, 17, 14, 30);

console.log(jadwal.year);
console.log(jadwal.month);
console.log(jadwal.day);
console.log(jadwal.hour);
console.log(jadwal.minute);
```

**Output:**

```text
2026
5
17
14
30
```

**Penjelasan:**

Constructor menerima beberapa parameter untuk membentuk tanggal dan waktu. Pada contoh tersebut, objek dibuat untuk tanggal 17 Mei 2026 pukul 14.30. Setiap properti seperti `year`, `month`, `day`, `hour`, dan `minute` digunakan untuk mengambil bagian informasi tertentu.

### code snipet 3 – Menambahkan dan Mengurangi Waktu

Metode `add()` dan `subtract()` digunakan untuk menambahkan atau mengurangi durasi waktu dari objek `Temporal.PlainDateTime`. Proses ini menghasilkan objek baru tanpa mengubah objek awal.

**Code:**

```javascript
const jadwal = Temporal.PlainDateTime.from("2026-05-17T14:30:00");

const lebihAwal = jadwal.subtract({ minutes: 30 });
const lebihAkhir = jadwal.add({ hours: 2 });

console.log(lebihAwal.toString());
console.log(lebihAkhir.toString());
```

**Output:**

```text
2026-05-17T14:00:00
2026-05-17T16:30:00
```

**Penjelasan:**

Objek `jadwal` menunjukkan tanggal 17 Mei 2026 pukul 14.30. Metode `subtract()` mengurangi waktu sebanyak 30 menit sehingga menjadi pukul 14.00. Sementara itu, metode `add()` menambahkan dua jam sehingga menghasilkan pukul 16.30.

### code snipet 4 – Membandingkan Dua PlainDateTime

Metode `equals()` digunakan untuk mengetahui apakah dua objek `Temporal.PlainDateTime` memiliki tanggal dan waktu yang sama.

**Code:**

```javascript
const jadwal1 = Temporal.PlainDateTime.from("2026-05-17T14:30:00");
const jadwal2 = Temporal.PlainDateTime.from("2026-05-17T14:30:00");

const hasil = jadwal1.equals(jadwal2);

console.log(hasil);
```

**Output:**

```text
true
```

**Penjelasan:**

Kedua objek memiliki tanggal dan waktu yang sama, yaitu 17 Mei 2026 pukul 14.30. Oleh karena itu, metode `equals()` menghasilkan nilai `true`. Jika tanggal atau waktunya berbeda, hasil perbandingan akan bernilai `false`.

### code snipet 5 – Mengubah Bagian Tanggal dan Waktu

Metode `with()` digunakan untuk membuat objek baru dengan mengubah bagian tertentu dari tanggal atau waktu. Bagian yang tidak diubah akan tetap mengikuti nilai sebelumnya.

**Code:**

```javascript
const jadwal = Temporal.PlainDateTime.from("2026-05-17T14:30:00");

const jadwalBaru = jadwal.with({
    month: 6,
    day: 20,
    hour: 15
});

console.log(jadwalBaru.toString());
console.log(jadwal.toString());
```

**Output:**

```text
2026-06-20T15:30:00
2026-05-17T14:30:00
```

**Penjelasan:**

Metode `with()` menghasilkan objek baru bernama `jadwalBaru` dengan bulan diubah menjadi Juni, tanggal menjadi 20, dan jam menjadi 15. Menit tetap bernilai 30 karena tidak diubah. Objek `jadwal` yang asli juga tetap sama karena `Temporal.PlainDateTime` bersifat immutable atau tidak dapat diubah secara langsung.

## Security and Privacy

Penggunaan `Temporal.PlainDateTime` perlu memperhatikan ketepatan pengelolaan informasi tanggal dan waktu, terutama ketika data tersebut digunakan untuk membuat jadwal atau menyimpan informasi pengguna.

Beberapa hal yang perlu diperhatikan adalah:

1. **Ketepatan Data:** Pastikan tanggal dan waktu yang dimasukkan sesuai dengan format yang digunakan agar tidak terjadi kesalahan dalam pengolahan data.
2. **Validasi Input:** Data tanggal dan waktu dari pengguna perlu diperiksa sebelum diproses untuk menghindari nilai yang tidak valid.
3. **Penggunaan Zona Waktu:** `Temporal.PlainDateTime` tidak menyimpan informasi zona waktu. Oleh karena itu, objek ini tidak boleh langsung dianggap sebagai waktu pasti yang berlaku secara global.
4. **Perlindungan Informasi Pribadi:** Data seperti jadwal konsultasi, janji temu, atau kegiatan pribadi harus dikelola dengan baik dan tidak dibagikan tanpa izin.
5. **Penanganan Kesalahan:** Program perlu menangani kesalahan ketika menerima tanggal atau waktu yang tidak valid agar aplikasi tidak berhenti secara tiba-tiba.
6. **Pemilihan Objek Temporal:** Jika aplikasi membutuhkan waktu yang terhubung dengan zona waktu tertentu, gunakan `Temporal.ZonedDateTime` atau tipe Temporal lain yang sesuai.

Dengan memperhatikan hal tersebut, penggunaan Temporal dapat membantu pengelolaan tanggal dan waktu menjadi lebih aman serta teratur.

## Technical Summary

Secara teknis, `Temporal.PlainDateTime` merupakan bagian dari Temporal API yang menyediakan cara untuk mengelola tanggal dan waktu tanpa informasi zona waktu.

Beberapa hal teknis yang berkaitan dengan objek ini adalah:

- Menggabungkan informasi tanggal dan waktu dalam satu objek.
- Menggunakan format ISO 8601 untuk merepresentasikan tanggal dan waktu.
- Dapat dibuat melalui constructor `new Temporal.PlainDateTime()` atau metode `Temporal.PlainDateTime.from()`.
- Mendukung pengambilan informasi melalui properti seperti `year`, `month`, `day`, `hour`, `minute`, dan `second`.
- Mendukung operasi penambahan dan pengurangan waktu melalui `add()` dan `subtract()`.
- Dapat membandingkan dua objek menggunakan `equals()` dan `compare()`.
- Dapat mengubah bagian tertentu dari tanggal dan waktu menggunakan `with()`.
- Menyediakan metode konversi string seperti `toString()`, `toJSON()`, dan `toLocaleString()`.
- Memiliki tingkat ketelitian hingga nanodetik.
- Bersifat immutable, sehingga operasi yang dilakukan akan menghasilkan objek baru tanpa mengubah objek sebelumnya.

Perlu diketahui bahwa `Temporal.PlainDateTime` tidak menunjukkan satu titik waktu yang pasti karena tidak memiliki zona waktu. Jika suatu aplikasi memerlukan informasi waktu yang terhubung dengan lokasi tertentu, data tersebut perlu dikombinasikan dengan zona waktu menggunakan tipe Temporal yang sesuai.

## Specifications

Spesifikasi teknis `Temporal.PlainDateTime` meliputi:

1. **Nama Teknologi:** JavaScript Temporal API.
2. **Objek:** `Temporal.PlainDateTime`.
3. **Standar:** ECMAScript Temporal.
4. **Fungsi Utama:** Mengelola tanggal dan waktu tanpa menyertakan zona waktu.
5. **Format Tanggal dan Waktu:** Menggunakan format ISO 8601.
6. **Tipe Data:** Objek Temporal.
7. **Ketelitian Waktu:** Mendukung jam, menit, detik, milidetik, mikrodetik, hingga nanodetik.
8. **Pembuatan Objek:** Menggunakan constructor atau metode `from()`.
9. **Pengolahan Data:** Mendukung penambahan, pengurangan, perbandingan, dan perubahan tanggal maupun waktu.
10. **Sifat Objek:** Immutable, yaitu nilai objek tidak diubah secara langsung setelah dibuat.

## Compability

`Temporal.PlainDateTime` merupakan fitur JavaScript modern yang dukungannya bergantung pada versi browser dan lingkungan JavaScript. Berdasarkan informasi kompatibilitas yang dicantumkan W3Schools, dukungan tersedia pada beberapa browser modern, sedangkan Safari belum tercantum sebagai browser yang telah mendukungnya secara langsung pada tabel tersebut.

| Browser | Versi minimum yang dicantumkan W3Schools |
|---|---|
| Google Chrome | 144 |
| Microsoft Edge | 144 |
| Mozilla Firefox | 139 |
| Opera | 128 |
| Safari | Belum didukung secara native menurut keterangan W3Schools |

Apabila browser belum mendukung Temporal secara langsung, pengembang dapat menggunakan **Temporal Polyfill** sebagai alternatif agar fitur Temporal dapat digunakan pada lingkungan yang kompatibel dengan polyfill tersebut.

Kompatibilitas dapat berubah seiring pembaruan browser. Oleh karena itu, pengembang perlu memeriksa dukungan fitur sebelum menggunakannya dalam aplikasi.

## Reference

W3Schools. (n.d.). JavaScript Temporal.PlainDateTime. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_temporal_plaindatetime.asp
