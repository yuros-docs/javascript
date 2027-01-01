---
date: 2026-12-27T19:02:00+07:00
title: "JavaScript Dates"
group: "JavaScript"
sorts: 28
terms: "programing"
owner: Aisha Kamila
description: "Comprehensive documentation on the Date object in JavaScript, including how to create it using 9 different constructor variations, millisecond-based storage, and methods for displaying dates."
---

## General
Objek **Date** di JavaScript memungkinkan pengembang bekerja dengan tanggal dan waktu. Objek ini bersifat **statis** (*static*), artinya jam pada komputer terus berjalan (*ticking*), namun objek `Date` yang sudah dibuat tidak ikut berubah secara otomatis. Secara default, JavaScript menggunakan zona waktu browser dan menampilkan tanggal sebagai string teks lengkap seperti `Mon Dec 28 2026 21:46:17 GMT+0700 (Western Indonesia Time)`[cite: 14].

## Attribute
Berikut adalah atribut, konstruktor, dan metode utama pada objek `Date` di JavaScript:
- **`new Date()`**: Membuat objek tanggal dengan tanggal dan waktu saat ini.
- **`new Date(date string)`**: Membuat objek tanggal dari string tanggal tertentu.
- **`new Date(year, month, ...)`**: Membuat objek tanggal menggunakan angka dengan urutan: tahun, bulan, hari, jam, menit, detik, dan milidetik.
  - Penomoran bulan di JavaScript dimulai dari `0` hingga `11` (`0` = Januari, `11` = Desember).
  - Nilai bulan di atas `11` atau hari melebihi batas maksimal tidak menimbulkan error, melainkan otomatis ditambahkan (*overflow*) ke tahun atau bulan berikutnya.
  - Jika hanya diberikan **1 parameter angka**, nilai tersebut akan dianggap sebagai **milidetik** (bukan tahun).
  - Tahun 1 dan 2 digit akan diinterpretasikan sebagai abad sebelumnya (`19xx`).
- **`new Date(milliseconds)`**: Membuat objek tanggal berdasarkan jumlah milidetik sejak *zero time* (`January 01, 1970 00:00:00 UTC`). Satu hari (24 jam) setara dengan `86.400.000` milidetik.
- **Metode Tampilan (*Displaying Dates*)**:
  - `toString()`: Mengonversi objek tanggal ke representasi string lengkap beserta zona waktu (otomatis dipanggil saat ditampilkan di HTML).
  - `toDateString()`: Mengonversi tanggal ke format yang lebih mudah dibaca manusia.
  - `toUTCString()`: Mengonversi tanggal ke string menggunakan standar UTC.
  - `toISOString()`: Mengonversi tanggal ke string menggunakan standar ISO[cite: 14].

## Example

### code snipet 1
**Membuat Objek Tanggal Saat Ini (`new Date()`)**
```javascript
const waktuSekarang = new Date();
console.log(waktuSekarang);
```

### code snipet 2
**Membuat Objek Tanggal dari String Teks**
```javascript
const jadwalRapat = new Date("August 17, 2026 09:30:00");
console.log(jadwalRapat);
```

### code snipet 3
**Membuat Objek Tanggal dari Format String ISO**
```javascript
const tanggalUjian = new Date("2026-12-28");
console.log(tanggalUjian);
```

### code snipet 4
**Menggunakan 7 Parameter (Tahun, Bulan, Hari, Jam, Menit, Detik, Milidetik)**
```javascript
// Bulan 0 = Januari, 5 = Juni
const waktuDetail = new Date(2026, 5, 15, 14, 20, 45, 500);
console.log(waktuDetail);
```

### code snipet 5
**Menggunakan 6 Parameter (Tanpa Milidetik)**
```javascript
const waktuTransaksi = new Date(2025, 0, 10, 8, 15, 30);
console.log(waktuTransaksi);
```

### code snipet 6
**Menggunakan 5 Parameter (Tahun, Bulan, Hari, Jam, Menit)**
```javascript
const pengingat = new Date(2026, 7, 20, 19, 0);
console.log(pengingat);
```

### code snipet 7
**Menggunakan 4 Parameter (Tahun, Bulan, Hari, Jam)**
```javascript
const jamBuka = new Date(2026, 3, 1, 9);
console.log(jamBuka);
```

### code snipet 8
**Menggunakan 3 Parameter (Tahun, Bulan, Hari)**
```javascript
const hariLahir = new Date(2000, 4, 12);
console.log(hariLahir);
```

### code snipet 9
**Menggunakan 2 Parameter (Tahun dan Bulan)**
```javascript
const awalBulan = new Date(2026, 11); // Desember 2026
console.log(awalBulan);
```

### code snipet 10
**Overflow Bulan Melebihi Indeks 11**
```javascript
// Bulan 14 otomatis menjadi Maret (indeks 2) di tahun berikutnya (2027)
const bulanOverflow = new Date(2026, 14, 10, 8, 0, 0);
console.log(bulanOverflow);
```

### code snipet 11
**Overflow Hari Melebihi Batas Bulan**
```javascript
// 32 Januari otomatis menjadi 1 Februari
const hariOverflow = new Date(2026, 0, 32, 12, 0, 0);
console.log(hariOverflow);
```

### code snipet 12
**Efek 1 Parameter Angka (Dianggap Milidetik, Bukan Tahun)**
```javascript
// Ini bukan tahun 2026, melainkan 2026 milidetik setelah 1 Jan 1970 UTC
const satuAngka = new Date(2026);
console.log(satuAngka);
```

### code snipet 13
**Interpretasi Tahun 2 Digit dan 1 Digit sebagai `19xx`**
```javascript
const tahunDuaDigit = new Date(95, 6, 17); // 17 Juli 1995
const tahunSatuDigit = new Date(5, 0, 1);  // 1 Januari 1905
console.log(tahunDuaDigit);
console.log(tahunSatuDigit);
```

### code snipet 14
**Membuat Tanggal dari Milidetik Positif dan Negatif (`Epoch`)**
```javascript
const nolMilidetik = new Date(0);                // 1 Jan 1970 00:00:00 UTC
const seratusMiliarPos = new Date(100000000000); // Setelah 1970
const seratusMiliarNeg = new Date(-100000000000);// Sebelum 1970
console.log(nolMilidetik, seratusMiliarPos, seratusMiliarNeg);
```

### code snipet 15
**Menghitung 1 Hari Penuh Menggunakan Milidetik (`24 * 60 * 60 * 1000`)**
```javascript
const satuHariMs = 24 * 60 * 60 * 1000; // 86400000 ms
const besokEpoch = new Date(satuHariMs);
console.log(besokEpoch);
```

### code snipet 16
**Menampilkan Tanggal ke String Standar dengan `toString()`**
```javascript
const acara = new Date(2026, 11, 28, 21, 46, 17);
console.log(acara.toString());
```

### code snipet 17
**Menampilkan Tanggal Lebih Ringkas dengan `toDateString()`**
```javascript
const hariIni = new Date();
console.log(hariIni.toDateString());
```

### code snipet 18
**Konversi ke Format Standar Internasional dengan `toUTCString()` dan `toISOString()`**
```javascript
const logSistem = new Date();
console.log("UTC:", logSistem.toUTCString());
console.log("ISO:", logSistem.toISOString());
```

## Security and Privacy
- **Manipulasi Waktu Sisi Klien**: Karena `new Date()` mengambil waktu dari sistem operasi perangkat pengguna, nilainya dapat diubah secara manual oleh pengguna. Untuk pencatatan waktu penting (*timestamp* transaksi, log keamanan, atau batas waktu ujian), selalu gunakan waktu dari server (*backend*).
- **Privasi Zona Waktu (*Fingerprinting*)**: Informasi zona waktu lokal yang otomatis disertakan oleh `toString()` dapat dimanfaatkan untuk *browser fingerprinting* guna melacak perkiraan lokasi geografis pengguna.
- **Konsistensi Data**: Hindari pengiriman string tanggal lokal antar sistem; gunakan format standar `toISOString()` (UTC) agar tidak terjadi selisih jadwal akibat perbedaan zona waktu.

## Technical Summary
Secara internal, JavaScript menyimpan objek `Date` sebagai satu angka integer yang merepresentasikan jumlah milidetik sejak **Unix Epoch** (`January 01, 1970 00:00:00 UTC`), dengan 1 hari setara `86.400.000` milidetik. Konstruktor `new Date()` mendukung 9 variasi pemanggilan argumen. Karena indeks bulan berbasis nol (`0–11`), pengembang harus berhati-hati saat memetakan input manusia (1–12) ke konstruktor angka. Selain itu, saat objek `Date` dirender ke dalam elemen HTML, JavaScript secara otomatis memanggil metode `toString()` sesuai spesifikasi ECMAScript[cite: 14].

## Spesifications
- **Bahasa Pemrograman**: JavaScript (ECMAScript)
- **Konstruktor**: `new Date()` (mendukung 9 variasi parameter)
- **Zero Time (Epoch)**: `January 01, 1970 00:00:00 UTC`
- **Konversi 1 Hari**: `86.400.000` milidetik (`24 * 60 * 60 * 1000`)
- **Indeks Bulan**: `0` (Januari) hingga `11` (Desember)
- **Metode Format Output**: `toString()`, `toDateString()`, `toUTCString()`, `toISOString()`[cite: 14]

## Compability

| Teknologi / Platform | Tingkat Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **ECMAScript 5 (ES5) ke Atas** | Penuh (100%) | Mendukung seluruh konstruktor `new Date()`, `toISOString()`, dan `toUTCString()`. |
| **Browser Modern (Chrome, Edge, Firefox, Safari)** | Penuh (100%) | Menggunakan zona waktu sistem perangkat secara default saat memanggil `toString()`. |
| **Node.js** | Penuh (100%) | Mendukung objek `Date` bawaan JavaScript dengan basis waktu UTC/lokal server. |
| **Standar ISO 8601** | Penuh (100%) | Didukung melalui input string tanggal ISO dan metode output `toISOString()`. |

## Reference
- Mozilla Developer Network (MDN). (n.d.). *Date - JavaScript*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date
- W3Schools. (n.d.). *JavaScript Date Objects*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_dates.asp
