---
date: 2026-12-28T11:00:00+07:00
title: "JavaScript Ternary Operator"
group: "JavaScript"
sorts: 1
terms: "programing"
owner: Sinta Nurjannah
description: "Panduan lengkap dan sederhana mengenai penggunaan operator ternary (conditional operator) di JavaScript untuk menulis percabangan if-else dalam satu baris."
---

## General
Operator ternary (sering juga disebut *conditional operator*) adalah cara singkat untuk menulis perintah kondisi `if...else` di JavaScript. Jika biasanya kita membutuhkan beberapa baris kode untuk mengecek suatu kondisi, dengan operator ternary kita bisa meringkasnya menjadi satu baris saja. Operator ini sangat berguna ketika kita ingin memberikan nilai ke sebuah variabel berdasarkan suatu kondisi tertentu.

## Attribute
- Sintaks Dasar: `variabel = (kondisi) ? nilaiJikaBenar : nilaiJikaSalah;`
- Jumlah Operand: 3 operand (satu kondisi, satu nilai untuk hasil benar/`true`, dan satu nilai untuk hasil salah/`false`).
- Simbol: Tanda tanya (`?`) sebagai pemisah kondisi dengan nilai benar, dan titik dua (`:`) sebagai pemisah nilai benar dengan nilai salah.
- Sifat: Merupakan *expression* (menghasilkan nilai), sehingga bisa langsung disimpan ke dalam variabel atau dicetak.

## Example
Berikut adalah lima contoh penerapan kode operator ternary dalam kasus sederhana beserta outputnya.

### Contoh 1
Cek Kelayakan Usia (Voting)
```javascript
let umur = 20;
let status = (umur >= 18) ? "Boleh memilih" : "Belum boleh memilih";
console.log(status);

Output:
```text
Boleh memilih
```

### Contoh 2
Menentukan Bilangan Ganjil atau Genap
```JavaScript
let angka = 7;
let hasil = (angka % 2 === 0) ? 
"Genap" : "Ganjil";
console.log(hasil);

Output:
```text
Ganjil
```

### Contoh 3
Memberikan Diskon Belanja
```JavaScript
let totalBelanja = 150000;
let diskon = (totalBelanja >= 100000) ? 
"Dapat diskon 10%" : "Tidak dapat diskon";
console.log(diskon);

Output:
```text
Dapat diskon 10%
```

### Contoh 4
Cek Status Kelulusan Ujian
```JavaScript
let nilai = 65;
let keterangan = (nilai >= 75) ? 
"Lulus" : "Remedial";
console.log(keterangan);

Output:
```text
Remedial
```

### Contoh 5
Pesan Sapaan Berdasarkan Waktu
```JavaScript
let jam = 9;
let sapaan = (jam < 12) ? "Selamat Pagi" : "Selamat Siang/Sore";
console.log(sapaan);

Output:
```text
Selamat Pagi
```

## Security and Privacy
- Validasi Data: Operator ternary aman digunakan untuk menentukan nilai default atau status, namun jangan mengandalkannya sendirian untuk keamanan autentikasi di sisi klien (client-side). Pastikan validasi penting tetap dilakukan di server (backend).
- Keterbacaan Kode: Hindari menumpuk operator ternary secara bersarang (nested ternary) terlalu banyak karena dapat menyulitkan proses debugging dan berpotensi menimbulkan celah logika yang tidak disadari.

## Technical Summary
Secara teknis, JavaScript akan mengevaluasi ekspresi kondisi di sebelah kiri tanda tanya (?) terlebih dahulu dan mengubahnya menjadi nilai boolean (true atau false). Jika hasilnya true, maka hanya ekspresi di antara ? dan : yang akan dieksekusi dan dikembalikan nilainya. Jika hasilnya false, hanya ekspresi setelah : yang akan dieksekusi. Ini disebut short-circuit evaluation untuk cabang yang tidak terpilih.

## Spesifications
- Standar: ECMAScript (ES1 dan versi setelahnya).
- Tipe Operator: Conditional (Ternary) Operator.
- Precedence (Prioritas): Cukup rendah (level 3), sehingga sering kali disarankan menggunakan tanda kurung () pada bagian kondisi agar lebih mudah dibaca.
- Associativity: Right-to-left (dari kanan ke kiri).

## Compability
| Teknologi / Browser | Dukungan Minimum | Keterangan |
| --- | --- | --- |
| Google Chrome | Versi 1 | Didukung penuh | 
| Mozilla Firefox | Versi 1 | Didukung penuh |
| Safari | Versi 1 | Didukung penuh |
| Microsoft Edge | Versi 12 | Didukung penuh |
| Node.js | Versi 0.1.0 | Didukung penuh |

## Reference
W3Schools. (n.d.). *JavaScript Conditions / Ternary Operator*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/js/js_if_ternary.asp