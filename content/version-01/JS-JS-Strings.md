---
date: 2026-12-24T09:00:00+07:00
title: "JavaScript Strings"
group: "JavaScript"
sorts: 164
terms: "programing"
owner: Insan Muliananda Hafiizh
description: "Guide to JavaScript strings covering quotes, ES6 template strings, the length property, escape characters, line breaks, and String objects."
---

# JavaScript Strings

## General
Dalam bahasa pemrograman JavaScript, *string* digunakan untuk menyimpan dan mengolah teks yang ditulis di dalam tanda kutip. Teks tersebut dapat berupa string kosong atau rangkaian karakter di dalam tanda kutip ganda (`"`), tanda kutip tunggal (`'`), maupun *backtick* (`` ` ``).

## Attributes
| Atribut / Sintaks / Karakter | Pengertian |
|---|---|
| `"..."` / `'...'` | Tanda kutip ganda dan tanda kutip tunggal untuk membuat *string* literal |
| `` `...` `` | *Backtick* (ES6 / JavaScript 2015) untuk membuat *template string* dan teks multibaris |
| `.length` | Properti bawaan untuk mengetahui panjang jumlah karakter dalam *string* |
| `\'` / `\"` / `\\` | Karakter *escape* untuk menyisipkan tanda kutip tunggal, tanda kutip ganda, dan *backslash* di dalam *string* |
| `\b` / `\f` / `\n` / `\r` / `\t` / `\v` | Urutan *escape* tambahan (*backspace*, *form feed*, baris baru, *carriage return*, tab horizontal, dan tab vertikal) |
| `new String(...)` | Membuat objek *string* (tidak disarankan karena memperlambat eksekusi dan memengaruhi perbandingan `===`) |

## Examples

### Menggunakan Tanda Kutip (Quotes)
*String* di JavaScript ditulis di dalam tanda kutip, baik menggunakan tanda kutip ganda maupun tanda kutip tunggal dengan fungsi yang sama.

#### Contoh asli
```javascript
let text = "John Doe";
```

#### 5 contoh tambahan
**1.**
```javascript
let nama = "Budi Santoso";
```

**2.**
```javascript
let kota = "Jakarta";
```

**3.**
```javascript
let sekolah = "SMA Negeri 1";
```

**4.**
```javascript
let buah = "Semangka";
```

**5.**
```javascript
let warna = "Biru";
```

#### Contoh asli (Kutipan Ganda dan Tunggal)

```javascript
let carName1 = "Volvo XC60"; // Double quotes
let carName2 = 'Volvo XC60'; // Single quotes
```

#### 5 contoh tambahan
**1.**
```javascript
let makanan1 = "Nasi Goreng"; // Kutip ganda
let makanan2 = 'Nasi Goreng'; // Kutip tunggal
```

**2.**
```javascript
let minuman1 = "Es Teh Manis"; // Kutip ganda
let minuman2 = 'Es Teh Manis'; // Kutip tunggal
```

**3.**
```javascript
let hari1 = "Senin"; // Kutip ganda
let hari2 = 'Senin'; // Kutip tunggal
```

**4.**
```javascript
let hewan1 = "Kucing"; // Kutip ganda
let hewan2 = 'Kucing'; // Kutip tunggal
```

**5.**
```javascript
let pelajaran1 = "Matematika"; // Kutip ganda
let pelajaran2 = 'Matematika'; // Kutip tunggal
```

### Tanda Kutip di Dalam Tanda Kutip
Tanda kutip boleh digunakan di dalam *string* selama tidak sama dengan tanda kutip pembungkus *string* tersebut.

#### Contoh asli
```javascript
let answer1 = "It's alright";
let answer2 = "He is called 'Johnny'";
let answer3 = 'He is called "Johnny"';
```

#### 5 contoh tambahan
**1.**

```javascript
let catatan1 = "Dia berkata 'Halo'";
let catatan2 = 'Dia berkata "Halo"';
let catatan3 = "Ini buku 'Rani'";
```

**2.**
```javascript
let pesan1 = "Judulnya 'Belajar Dasar'";
let pesan2 = 'Judulnya "Belajar Dasar"';
let pesan3 = "Pesan dari 'Budi'";
```

**3.**
```javascript
let info1 = "Toko 'Berkah Jaya'";
let info2 = 'Toko "Berkah Jaya"';
let info3 = "Catatan milik 'Siti'";
```

**4.**
```javascript
let kalimat1 = "Kata kuncinya 'Aman'";
let kalimat2 = 'Kata kuncinya "Aman"';
let kalimat3 = "Nama panggilan 'Adi'";
```

**5.**
```javascript
let label1 = "Menu 'Sarapan Pagi'";
let label2 = 'Menu "Sarapan Pagi"';
let label3 = "Daftar milik 'Rina'";
```

### Template Strings (Tanda Backtick)
*Template string* diperkenalkan pada ES6 (JavaScript 2015) menggunakan tanda `` ` `` dan memungkinkan penulisan tanda kutip tunggal, tanda kutip ganda, serta teks lebih dari satu baris.

#### Contoh asli
```javascript
let text = `He's often called "Johnny"`;
```

#### 5 contoh tambahan
**1.**
```javascript
let sapaan = `Halo, nama saya "Budi" dan ini catatan 'pertama'`;
```

**2.**
```javascript
let kutipan = `Ibu berkata "Jangan lupa sarapan" hari ini`;
```

**3.**
```javascript
let judul = `Panduan 'Lengkap' Pemrograman`;
```

**4.**
```javascript
let pengumuman = `Jadwal "Ujian" dimulai pukul 08.00`;
```

**5.**
```javascript
let catatan = `Catatan 'penting' untuk kelas XI`;
```

### String Length
Gunakan properti `.length` untuk mengetahui panjang suatu *string*.

#### Contoh asli
```javascript
let text = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
let length = text.length;
```

#### 5 contoh tambahan
**1.**
```javascript
let kata = "Indonesia";
let panjang = kata.length;
```

**2.**
```javascript
let nama = "Siti Aminah";
let jumlahHuruf = nama.length;
```

**3.**
```javascript
let kalimat = "Belajar menulis kode";
let panjangKalimat = kalimat.length;
```

**4.**
```javascript
let kota = "Bandung";
let panjangKota = kota.length;
```

**5.**
```javascript
let pesan = "Selamat pagi";
let panjangPesan = pesan.length;
```

### Escape Characters
Karakter *backslash* (`\`) digunakan sebagai karakter *escape* agar karakter khusus dapat diperlakukan sebagai bagian dari *string*.

#### Contoh asli (Kutipan Ganda)
```javascript
let text = "We are the so-called \"Vikings\" from the north.";
```

#### 5 contoh tambahan
**1.**
```javascript
let kalimat = "Dia menulis kata \"Merdeka\" di papan tulis.";
```

**2.**
```javascript
let pesan = "Pesan singkat: \"Sampai jumpa besok\".";
```

**3.**
```javascript
let judul = "Buku berjudul \"Kisah Nusantara\" sudah terbit.";
```

**4.**
```javascript
let sapaan = "Guru menyapa \"Selamat pagi\" kepada siswa.";
```

**5.**
```javascript
let catatan = "Tanda penting bertuliskan \"Hati-hati\".";
```

#### Contoh asli (Kutipan Tunggal)
```javascript
let text= 'It\'s alright.';
```

#### 5 contoh tambahan
**1.**

```javascript
let nama = 'Buku ini milik budi\'s teman.';
```

**2.**
```javascript
let kalimat = 'Hari ini cuacanya cerah\'s sekali.';
```

**3.**
```javascript
let catatan = 'Catatan kelas 7\'s sudah lengkap.';
```

**4.**
```javascript
let pesan = 'Jawaban soal nomor 2\'s sudah benar.';
```

**5.**
```javascript
let info = 'Jadwal latihan hari jumat\'s sore.';
```

#### Contoh asli (Backslash)
```javascript
let text = "The character \\ is called backslash.";
```

#### 5 contoh tambahan
**1.**
```javascript
let simbol = "Karakter \\ adalah garis miring terbalik.";
```

**2.**
```javascript
let kode = "Pemisah folder sering ditulis dengan \\ pada sistem tertentu.";
```

**3.**
```javascript
let contoh = "Gunakan \\\\ untuk menulis satu backslash di dalam teks.";
```

**4.**
```javascript
let catatan = "Tanda \\ muncul di antara dua kata.";
```

**5.**
```javascript
let panduan = "Perhatikan penulisan karakter \\ pada string.";
```

### Memecah Baris Kode yang Panjang
Baris kode yang panjang dapat dipecah setelah operator atau dengan menggabungkan *string* menggunakan operator `+` agar lebih mudah dibaca.

#### Contoh asli (Setelah Operator)
```javascript
document.getElementById("demo").innerHTML =
"Hello Dolly!";
```

#### 5 contoh tambahan
**1.**
```javascript
document.getElementById("demo").innerHTML =
"Selamat datang di kelas belajar!";
```

**2.*
```javascript
document.getElementById("demo").innerHTML =
"Daftar tugas hari ini sudah diperbarui.";
```

**3.**
```javascript
document.getElementById("demo").innerHTML =
"Silakan periksa kembali data yang dimasukkan.";
```

**4.**
```javascript
document.getElementById("demo").innerHTML =
"Hasil perhitungan telah ditampilkan.";
```

**5.**
```javascript
document.getElementById("demo").innerHTML =
"Terima kasih sudah membaca catatan ini.";
```

#### Contoh asli (Penggabungan String dengan `+`)
```javascript
document.getElementById("demo").innerHTML = "Hello " +
"Dolly!";
```

#### 5 contoh tambahan
**1.**
```javascript
document.getElementById("demo").innerHTML = "Selamat " +
"pagi semuanya!";
```

**2.**
```javascript
document.getElementById("demo").innerHTML = "Belajar " +
"dasar pemrograman.";
```

**3.**
```javascript
document.getElementById("demo").innerHTML = "Kota asal: " +
"Surabaya.";
```

**4.**
```javascript
document.getElementById("demo").innerHTML = "Total nilai: " +
"88.";
```

**5.**
```javascript
document.getElementById("demo").innerHTML = "Status tugas: " +
"Selesai.";
```

### Template Strings Multibaris
*Template string* dengan tanda `` ` `` mengizinkan penulisan teks dalam beberapa baris secara langsung.

#### Contoh asli
```javascript
let text =
`The quick
brown fox
jumps over
the lazy dog`;
```

#### 5 contoh tambahan
**1.**
```javascript
let daftar =
`Apel
Jeruk
Mangga
Pisang`;
```

**2.**
```javascript
let jadwal =
`Senin: Matematika
Selasa: Bahasa Indonesia
Rabu: IPA`;
```

**3.**
```javascript
let sapaan =
`Halo teman-teman,
Selamat belajar
di rumah.`;
```

**4.**
```javascript
let menu =
`Nasi goreng
Mie rebus
Es jeruk`;
```

**5.**
```javascript
let catatan =
`Baris pertama
Baris kedua
Baris ketiga`;
```

### JavaScript Strings as Objects
*String* umumnya dibuat sebagai nilai primitif (*string literal*), tetapi dapat juga dibuat sebagai objek menggunakan kata kunci `new String()`. Penggunaan objek *string* tidak disarankan karena memperlambat eksekusi dan memengaruhi hasil perbandingan `==` serta `===`.

#### Contoh asli (Literal vs Objek String)
```javascript
let x = "John";
let y = new String("John");
```

#### 5 contoh tambahan
**1.**
```javascript
let a = "Budi";
let b = new String("Budi");
```

**2.**
```javascript
let p = "Apel";
let q = new String("Apel");
```

**3.**
```javascript
let u = "Merah";
let v = new String("Merah");
```

**4.**
```javascript
let m = "Buku";
let n = new String("Buku");
```

**5.**
```javascript
let s = "Pagi";
let t = new String("Pagi");
```

#### Contoh asli (Perbandingan dengan `==`)
```javascript
let x = "John";
let y = new String("John");
```

#### 5 contoh tambahan
**1.**
```javascript
let a = "Siti";
let b = new String("Siti");
let samaNilai = (a == b);
```

**2.**
```javascript
let p = "Biru";
let q = new String("Biru");
let samaNilai = (p == q);
```

**3.*
```javascript
let u = "Meja";
let v = new String("Meja");
let samaNilai = (u == v);
```

**4.**
```javascript
let m = "Kopi";
let n = new String("Kopi");
let samaNilai = (m == n);
```

**5.**
```javascript
let s = "Siang";
let t = new String("Siang");
let samaNilai = (s == t);
```

#### Contoh asli (Perbandingan dengan `===`)
```javascript
let x = "John";
let y = new String("John");
```

#### 5 contoh tambahan
**1.**
```javascript
let a = "Siti";
let b = new String("Siti");
let samaTipeDanNilai = (a === b);
```

**2.**
```javascript
let p = "Biru";
let q = new String("Biru");
let samaTipeDanNilai = (p === q);
```

**3.**
```javascript
let u = "Meja";
let v = new String("Meja");
let samaTipeDanNilai = (u === v);
```

**4.**
```javascript
let m = "Kopi";
let n = new String("Kopi");
let samaTipeDanNilai = (m === n);
```

**5.**
```javascript
let s = "Siang";
let t = new String("Siang");
let samaTipeDanNilai = (s === t);
```

#### Contoh asli (Dua Objek String Terpisah: `x == y` dan `x === y`)
```javascript
let x = new String("John");
let y = new String("John");
```

#### 5 contoh tambahan
**1.**
```javascript
let a = new String("Budi");
let b = new String("Budi");
let cekLonggar = (a == b);
let cekKetat = (a === b);
```

**2.**
```javascript
let p = new String("Apel");
let q = new String("Apel");
let cekLonggar = (p == q);
let cekKetat = (p === q);
```

**3.**
```javascript
let u = new String("Merah");
let v = new String("Merah");
let cekLonggar = (u == v);
let cekKetat = (u === v);
```

**4.**
```javascript
let m = new String("Buku");
let n = new String("Buku");
let cekLonggar = (m == n);
let cekKetat = (m === n);
```

**5.**
```javascript
let s = new String("Pagi");
let t = new String("Pagi");
let cekLonggar = (s == t);
let cekKetat = (s === t);
```

## Security and Privacy
Tidak terdapat dampak langsung terhadap keamanan atau privasi pada contoh dasar ini. Namun, hindari menyimpan informasi pribadi atau data sensitif di dalam kode klien dan pastikan konten yang ditampilkan ke antarmuka web melalui `.innerHTML` tidak memuat masukan pengguna yang belum disanitasi agar terhindar dari risiko *Cross-Site Scripting* (XSS).

## Technical Summary
*String* primitif di JavaScript bersifat *immutable* (tidak dapat diubah secara langsung setelah dibuat), sementara pembandingan dua objek `new String()` akan mengevaluasi referensi objek sehingga menghasilkan `false` saat dibandingkan antarobjek yang berbeda.

## Specifications
Tipe data *string* primitif, *template literal* (ES6 / ECMAScript 2015), urutan karakter *escape*, dan konstruktor `String` pada standar bahasa JavaScript (ECMAScript).

## Compatibility
Didukung oleh seluruh peramban web modern; *template string* (`` ` ``) tersedia sejak ECMAScript 2015 (ES6).

## References
W3Schools JavaScript Strings: https://www.w3schools.com/js/js_strings.asp