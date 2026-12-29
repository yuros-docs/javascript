---
date: 2026-12-27T23:23:00+07:00
title: Perulangan For pada JavaScript (JavaScript For Loop)
group: JavaScript
sorts: 92
terms: programming, javascript, loop, for loop, iteration, scope
owner: Muhammad Syafiq Misy'al
description: A comprehensive guide to the syntax structure, the three optional expressions (exp 1, exp 2, exp 3), and variable scope behavior (var vs. let) in JavaScript for loops.
---

## General
Dalam pemrograman JavaScript, **For Loop (Perulangan For)** digunakan untuk mengeksekusi suatu blok kode secara berulang-ulang sesuai dengan jumlah iterasi yang ditentukan. Perulangan ini merupakan konsep fundamental ketika Anda ingin menjalankan aksi yang sama berkali-kali, misalnya menampilkan deretan angka atau menelusuri seluruh elemen di dalam sebuah array.

Pernyataan `for` bekerja dengan mengandalkan tiga buah ekspresi opsional di dalam tanda kurung—yaitu `exp 1` (inisialisasi), `exp 2` (kondisi berhenti), dan `exp 3` (pembaruan nilai)—untuk mengontrol kapan perulangan dimulai, berapa lama ia berjalan, dan kapan ia harus berhenti.

## Attribute
Berikut adalah rincian struktur sintaks, ekspresi, serta konsep cakupan variabel (*scope*) pada JavaScript For Loop:

* **Sintaks Dasar (`for (exp 1; exp 2; exp 3) { ... }`)**: Kerangka utama perulangan yang memisahkan ketiga ekspresi menggunakan tanda titik koma (`;`).
* **Ekspresi 1 (`exp 1` - Inisialisasi)**: Dieksekusi **satu kali** sebelum blok kode perulangan dimulai, umumnya dipakai untuk mendeklarasikan variabel penghitung (*counter*) seperti `let i = 0`. Bersifat opsional jika variabel sudah dideklarasikan sebelumnya.
* **Ekspresi 2 (`exp 2` - Kondisi Evaluasi)**: Menentukan syarat berjalannya blok kode. Jika bernilai `true`, perulangan berlanjut; jika bernilai `false`, perulangan berhenti. Bersifat opsional, namun jika dikosongkan wajib menyertakan perintah `break` di dalam blok agar tidak terjadi *infinite loop* yang membuat browser *crash*.
* **Ekspresi 3 (`exp 3` - Pembaruan Nilai)**: Dieksekusi **setiap kali** setelah blok kode selesai dijalankan, misalnya `i++`, `i--`, atau `i = i + 15`. Bersifat opsional jika pembaruan nilai sudah dilakukan di dalam tubuh perulangan.
* **Loop Scope (`var` vs `let`)**: Penggunaan `var` di dalam `for` akan mendeklarasikan ulang dan menimpa variabel bernama sama di luar perulangan (*function/global scope*), sedangkan `let` membatasi visibilitas variabel hanya di dalam blok perulangan tersebut (*block scope*).

## Example
Berikut adalah 5 contoh implementasi JavaScript For Loop beserta variasi penggunaan ekspresi dan *scope*-nya lengkap dengan output-nya.

### Code Snippet 1: Perulangan Dasar Menampilkan Deret Angka
Contoh utama dari materi untuk mencetak teks beserta nilai penghitung `i` dari angka 0 hingga 4.

```javascript
let text = "";

for (let i = 0; i < 5; i++) {
  text += "The number is " + i + "\n";
}

console.log(text);
```

**Output:**
```text
The number is 0
The number is 1
The number is 2
The number is 3
The number is 4
```

### Code Snippet 2: Menelusuri Elemen Array dengan For Loop
Menggunakan perulangan `for` dan properti `.length` untuk mengumpulkan seluruh nama mobil dari array `cars`.

```javascript
const cars = ["BMW", "Volvo", "Saab", "Ford"];
let len = cars.length;

let text = "";
for (let i = 0; i < len; i++) {
  text += cars[i] + " ";
}

console.log("Daftar Mobil:", text.trim());
```

**Output:**
```text
Daftar Mobil: BMW Volvo Saab Ford
```

### Code Snippet 3: Menghilangkan Ekspresi 1 (`exp 1`)
Mendeklarasikan variabel awal `let i = 2` di luar struktur `for` sehingga bagian pertama di dalam tanda kurung dibiarkan kosong (`for (; i < len; i++)`).

```javascript
const cars = ["BMW", "Volvo", "Saab", "Ford"];
let len = cars.length;

let i = 2;
let text = "";

for (; i < len; i++) {
  text += cars[i] + "\n";
}

console.log(text.trim());
```

**Output:**
```text
Saab
Ford
```

### Code Snippet 4: Menghilangkan Ekspresi 1 dan Ekspresi 3 (`exp 1` & `exp 3`)
Memindahkan inisialisasi `i = 0` ke luar perulangan dan menempatkan `i++` di dalam blok kode sehingga struktur menjadi `for (; i < len; )`.

```javascript
const cars = ["BMW", "Volvo", "Saab", "Ford"];
let len = cars.length;

let i = 0;
let text = "";

for (; i < len; ) {
  text += cars[i] + "\n";
  i++;
}

console.log(text.trim());
```

**Output:**
```text
BMW
Volvo
Saab
Ford
```

### Code Snippet 5: Perbandingan Loop Scope antara `var` dan `let`
Mendemonstrasikan bagaimana deklarasi `var` menimpa variabel luar, sementara `let` menjaga nilai variabel luar tetap aman.

```javascript
// Menggunakan var
var a = 5;
for (var a = 0; a < 10; a++) {
  // proses perulangan
}
console.log("Nilai 'a' (var) setelah loop:", a);

// Menggunakan let
let b = 5;
for (let b = 0; b < 10; b++) {
  // proses perulangan
}
console.log("Nilai 'b' (let) setelah loop:", b);
```

**Output:**
```text
Nilai 'a' (var) setelah loop: 10
Nilai 'b' (let) setelah loop: 5
```

## Security and Privacy
* **Pencegahan Denial of Service (DoS) akibat Infinite Loop**: Jika pengembang menghilangkan `exp 2` (kondisi berhenti) atau salah menuliskan logika terminasi (misalnya kondisi selalu bernilai `true`), mesin JavaScript akan terjebak dalam perulangan tak terbatas. Di lingkungan browser, hal ini menyebabkan *tab* membeku (*freeze*) atau *crash* akibat konsumsi CPU 100%, sedangkan pada server Node.js dapat melumpuhkan *event loop*. Selalu pastikan kondisi berhenti valid atau gunakan pernyataan `break` sebagai pengaman.
* **Isolasi Variabel dengan `let` untuk Mencegah Kebocoran State**: Menggunakan `var` di dalam perulangan berisiko mencemari *scope* global/fungsi dan menimpa variabel penting yang memiliki nama identik di luar blok perulangan. Selalu gunakan `let` pada `exp 1` untuk menjamin isolasi data (*block-level encapsulation*).

## Technical Summary
* **Urutan Eksekusi Siklus**:
  1. `exp 1` dijalankan sekali di awal.
  2. `exp 2` dievaluasi; jika `false`, perulangan langsung berhenti.
  3. Blok kode di dalam kurung kurawal `{ ... }` dieksekusi.
  4. `exp 3` dijalankan untuk memperbarui variabel penghitung, lalu alur kembali ke langkah 2.
* **Optimasi Panjang Array**: Menyimpan nilai `cars.length` ke dalam variabel terpisah (`let len = cars.length`) sebelum perulangan mencegah mesin JavaScript membaca ulang properti panjang array pada setiap iterasi.
* **Fleksibilitas Step**: Ekspresi ketiga tidak terbatas pada penambahan satu angka (`i++`), tetapi mendukung pengurangan (`i--`), kelipatan (`i += 15`), maupun ekspresi matematika lainnya.

## Specifications
| Komponen Teknis | Spesifikasi |
| :--- | :--- |
| **Bahasa Pemrograman** | JavaScript (ECMAScript / ES1 ke atas; dukungan `let` mulai ES6/ES2015) |
| **Sintaks Pernyataan** | `for ([initialization]; [condition]; [afterthought]) statement` |
| **Pemisah Ekspresi** | Dua tanda titik koma (`;`) wajib ada meskipun ekspresi dikosongkan |
| **Kata Kunci Kontrol Alur** | `break` (menghentikan loop paksa), `continue` (melompati iterasi saat ini) |
| **Cakupan Variabel** | *Block Scope* (dengan `let`) / *Function & Global Scope* (dengan `var`) |

## Compatibility
Tabel berikut merangkum kompatibilitas JavaScript For Loop beserta fitur *block scope*-nya terhadap berbagai lingkungan eksekusi:

| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Semua Browser Modern (Chrome, Edge, Firefox, Safari)** | Kompatibel Penuh | Mendukung penuh sintaks `for` maupun deklarasi `let` di dalam header perulangan. |
| **Internet Explorer (IE 11)** | Kompatibel | Mendukung `for` standar dan dukungan dasar `let` (dengan catatan perilaku *per-iteration binding* ES6 penuh hadir di browser modern). |
| **Node.js / Deno / Bun** | Kompatibel Penuh | Berjalan secara *native* di seluruh versi *runtime* JavaScript sisi server. |
| **TypeScript** | Kompatibel Penuh | Mendukung sintaks yang sama persis lengkap dengan inferensi tipe otomatis pada variabel penghitung. |

## Reference
- Refsnes Data. (2026). *JavaScript For Loop*. W3Schools. https://www.w3schools.com/js/js_loop_for.asp