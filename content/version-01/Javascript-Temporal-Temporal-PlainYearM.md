---
date: 2026-12-29T06:12:00+07:00
title: "JS Temporal PlainYearMonth"
group: "JavaScript"
sorts: 300
terms: "programing"
owner: Ayu Kamila
description: "Understanding the `Temporal.PlainYearMonth` object for managing year and month data in JavaScript."
---

## General
Temporal.PlainYearMonth merupakan objek dalam JavaScript yang digunakan untuk merepresentasikan informasi tahun dan bulan tanpa menyertakan tanggal maupun waktu. Objek ini menggunakan kalender ISO 8601 sehingga dapat membantu mengelola data yang hanya membutuhkan informasi bulan dan tahun, seperti periode laporan, jadwal bulanan, atau pencatatan berdasarkan bulan.
Sebagai contoh, nilai 2026-05 menunjukkan bulan Mei tahun 2026. Objek ini hanya menyimpan informasi tahun dan bulan, bukan tanggal tertentu dalam bulan tersebut.

### Membuat Objek PlainYearMonth
Objek Temporal.PlainYearMonth dapat dibuat melalui beberapa cara, yaitu menggunakan constructor new, metode from() dengan objek, atau metode from() menggunakan string berformat ISO/RFC 9557.
Ketiga cara tersebut menghasilkan objek yang merepresentasikan tahun dan bulan. Perbedaannya terletak pada bentuk data yang digunakan sebagai input.

### Membuat PlainYearMonth dengan new 
Constructor new Temporal.PlainYearMonth() digunakan untuk membuat objek baru dengan memasukkan nilai tahun dan bulan berupa bilangan bulat (integer).
**Contoh:**
```
const date = new Temporal.PlainYearMonth(2026, 5);

console.log(date.toString());
```
**Output:**
```
2026-05
```
Pada contoh tersebut, angka 2026 menunjukkan tahun dan angka 5 menunjukkan bulan Mei. Keduanya digunakan sebagai parameter untuk membentuk objek PlainYearMonth.

### PlainYearMonth from(object)
Metode Temporal.PlainYearMonth.from() dapat digunakan dengan memasukkan sebuah objek yang memiliki properti year dan month. Cara ini memungkinkan data tahun dan bulan ditulis dalam bentuk pasangan properti.
**Contoh:**
```
const date = Temporal.PlainYearMonth.from({
  year: 2026,
  month: 5
});

console.log(date.toString());
```
**Output:**
```
2026-05
```
Kode tersebut membuat objek berdasarkan nilai year dan month yang diberikan. Hasilnya sama seperti penggunaan constructor new, yaitu objek yang mewakili Mei 2026.

### PlainYearMonth from(RFC 9557)
Selain menggunakan objek, metode from() juga dapat menerima string dengan format ISO/RFC 9557. Format ini memungkinkan tahun dan bulan ditulis secara langsung dalam bentuk teks.
**Contoh:**
```
const date = Temporal.PlainYearMonth.from("2025-05");

console.log(date.toString());
```
**Output:**
```
2025-05
```
W3Schools juga menunjukkan bahwa string yang menyertakan tanggal lengkap tetap dapat digunakan. Namun, bagian tanggal akan diabaikan karena PlainYearMonth hanya mengambil informasi tahun dan bulan.

**Contoh:**
```
const date = Temporal.PlainYearMonth.from("2025-05-17");

console.log(date.toString());
```
**Output:**
```
2025-05
```

### Temporal.PlainYearMonth Properties
Objek PlainYearMonth memiliki sejumlah properti yang digunakan untuk memperoleh informasi mengenai tahun, bulan, dan kalender yang digunakan. Properti tersebut dapat membantu pengguna mengetahui karakteristik dari objek tanggal yang telah dibuat.
Beberapa informasi yang dapat diperoleh meliputi jumlah hari dalam bulan, jumlah hari dalam tahun, nomor bulan, kode bulan, serta informasi apakah tahun tersebut merupakan tahun kabisat.

### Convert to PlainDate
Objek PlainYearMonth dapat dikonversi menjadi objek PlainDate menggunakan metode toPlainDate(). Metode ini membutuhkan informasi hari melalui objek sebagai parameter.
**Contoh:**
```
const yearMonth = new Temporal.PlainYearMonth(2026, 5);
const date = yearMonth.toPlainDate({ day: 17 });

console.log(date.toString());
```
**Output:**
```
2026-05-17
```
Pada contoh tersebut, objek yang awalnya hanya menyimpan tahun dan bulan diubah menjadi tanggal lengkap dengan menambahkan hari ke-17. Hasilnya adalah tanggal 17 Mei 2026.

### PlainYearMonth add() dan subtract()
Objek PlainYearMonth menyediakan metode add() dan subtract() untuk melakukan perhitungan berdasarkan tahun dan bulan. Kedua metode menerima objek durasi sebagai parameter.
Metode add() digunakan untuk menambahkan durasi, sedangkan subtract() digunakan untuk mengurangi durasi dari objek yang sudah dibuat. Hasil operasi akan berupa objek PlainYearMonth baru.
**Contoh penggunaan add():**
```
const d1 = Temporal.PlainYearMonth.from("2026-05");

const d2 = d1.add({
  years: 2,
  months: 2
});

console.log(d2.toString());
```
**Output:**
```
2028-07
```
Kode tersebut menambahkan dua tahun dan dua bulan dari Mei 2026 sehingga menghasilkan Juli 2028.

### The with() Method
Metode with() digunakan untuk membuat objek PlainYearMonth baru dengan mengganti bagian tertentu dari objek sebelumnya. Misalnya, pengguna dapat mengganti nilai bulan tanpa harus membuat ulang seluruh objek.
**Contoh:**
```
const date = Temporal.PlainYearMonth.from("2026-05");

const newDate = date.with({
  month: 12
});

console.log(newDate.toString());
```
**Output:**
```
2026-12
```
Pada contoh tersebut, metode with() mengganti bulan Mei menjadi bulan Desember. Tahun tetap menggunakan nilai sebelumnya, yaitu 2026.

## Attribute
- **Temporal.PlainYearMonth:** Objek untuk merepresentasikan tahun dan bulan.
- **new Temporal.PlainYearMonth():** Membuat objek menggunakan parameter tahun dan bulan.
- **from():** Membuat objek dari objek lain atau string.
- **toPlainDate():** Mengubah objek menjadi PlainDate dengan menambahkan informasi hari.
- **add():** Menambahkan durasi tahun atau bulan.
- **subtract():** Mengurangi durasi tahun atau bulan.
- **with():** Membuat objek baru dengan mengganti nilai properti tertentu.
- **year:** Menampilkan nilai tahun.
- **month:** Menampilkan nomor bulan.
- **monthCode:** Menampilkan kode bulan.
- **daysInMonth:** Menampilkan jumlah hari dalam bulan.
- **daysInYear:** Menampilkan jumlah hari dalam tahun.
- **inLeapYear:** Menunjukkan apakah tahun termasuk tahun kabisat.
- **calendarId:** Menampilkan identitas kalender yang digunakan.

## Example
###  code snipet 1: Membuat PlainYearMonth dengan Constructor
```
const date = new Temporal.PlainYearMonth(2026, 5);

console.log(date.toString());
```
**Output:**
```
2026-05
```
**Penjelasan:** Constructor digunakan untuk membuat objek dengan memasukkan tahun 2026 dan bulan 5. Hasilnya adalah objek yang merepresentasikan Mei 2026.

###  code snipet 2: Membuat PlainYearMonth dengan from()
```
const date = Temporal.PlainYearMonth.from({
  year: 2026,
  month: 8
});

console.log(date.toString());
```
**Output:**
```
2026-08
```
**Penjelasan:** Metode from() menerima objek yang berisi properti year dan month. Program menghasilkan objek yang menunjukkan Agustus 2026.

###  code snipet 3: Membuat PlainYearMonth dari String
```
const date = Temporal.PlainYearMonth.from("2025-05-17");

console.log(date.toString());
```
**Output:**
```
2025-05
```
**Penjelasan:** String yang dimasukkan berisi tahun, bulan, dan tanggal. Namun, objek PlainYearMonth hanya mengambil informasi tahun dan bulan sehingga bagian tanggal tidak digunakan.

###  code snipet 4: Menambahkan Durasi dengan add()
```
const date = Temporal.PlainYearMonth.from("2026-05");

const newDate = date.add({
  years: 1,
  months: 3
});

console.log(newDate.toString());
```
**Output:**
```
2027-08
```
**Penjelasan:** Metode add() menambahkan satu tahun dan tiga bulan dari Mei 2026. Hasil perhitungannya adalah Agustus 2027.

###  code snipet 5: Mengubah Bulan dengan with()
```
const date = Temporal.PlainYearMonth.from("2026-05");

const newDate = date.with({
  month: 12
});

console.log(newDate.toString());
```
**Output:**
```
2026-12
```
**Penjelasan:** Metode with() mengganti nilai bulan dari 5 menjadi 12. Tahun tidak berubah sehingga hasilnya menunjukkan Desember 2026.

## Security and Privacy
Temporal.PlainYearMonth digunakan untuk mengelola informasi tahun dan bulan. Objek ini berfokus pada representasi data kalender dan tidak secara langsung mengakses informasi pribadi atau data pengguna.

## Technical Summary
Temporal.PlainYearMonth merupakan objek JavaScript yang merepresentasikan tahun dan bulan berdasarkan kalender ISO 8601 tanpa menyertakan waktu. Objek ini dapat dibuat melalui constructor new maupun metode from(). Selain itu, tersedia metode untuk melakukan perhitungan, mengubah nilai properti, dan mengonversi objek menjadi PlainDate.

## Spesifications
- **Bahasa pemrograman:** JavaScript.
- **Kategori:** JavaScript Temporal.
- **Nama objek:** Temporal.PlainYearMonth.
- **Format kalender:** ISO 8601.
- **Representasi data:** Tahun dan bulan.
- **Metode pembuatan:** Constructor new dan from().
- **Metode pengolahan:** add(), subtract(), with(), dan toPlainDate().
  
## Compability
| Browser | Dukungan |
|---|---|
| Google Chrome | Bergantung pada dukungan Temporal |
| Mozilla Firefox | Bergantung pada dukungan Temporal |
| Microsoft Edge | Bergantung pada dukungan Temporal |
| Safari | Bergantung pada dukungan Temporal |
| Opera | Bergantung pada dukungan Temporal |

## Reference
- - W3Schools. (n.d.). JavaScript PlainYearMonth. https://www.w3schools.com/js/js_temporal_plainyearmonth.asp
