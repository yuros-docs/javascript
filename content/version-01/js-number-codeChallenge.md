---
date: 2026-12-29T19:04:00+07:00
title: "JavaScript Numbers Code Challenge"
group: "JavaScript"
sorts: 104 
terms: "programing"
owner: Annisa Salsabila
description: "Example of a JavaScript numbers code challenge"
---  
## General

Code challenge ini melatih pengolahan angka pada JavaScript, yaitu mengubah teks menjadi angka, menghitung, membatasi angka desimal, dan menampilkan hasilnya pada halaman HTML.

Contoh intruksi  
Di dalam `<script>`, selesaikan langkah-langkah berikut:
1. Ubah nilai `a` menjadi angka dengan `Number()` dan tambahkan `b`. Simpan hasilnya di `sum`.
2. Bagi nilai `sum` dengan 2, lalu simpan hasilnya dalam variabel `half`
3. Gunakan `toFixed()` untuk membatasi nilai `half` menjadi 2 angka di belakang koma. Simpan hasilnya dalam variabel teks.
4. Tampilkan hasil perhitungan pada elemen HTML yang memiliki id="demo".
Halaman tersebut akan menampilkan hasil Sum: 15, half 7.50

## Attribute
| Fitur | Fungsi |
|---|---|
| `Number()` | Mengubah nilai menjadi angka. |
| `toFixed()` | Membatasi jumlah angka di belakang koma, hasilnya berupa string. |
| `Number.isInteger()` | Memeriksa apakah suatu nilai bilangan bulat. |
| `%` | Menghitung sisa pembagian. |
| `innerHTML` | Menampilkan hasil pada elemen HTML. |

## Example
### Contoh 1
```
<!DOCTYPE html>
<html>
<body>

<h2>Numbers</h2>
<p id="demo"></p>

<script>
let a = 70;
let b = 90;
let c = 85;

let rataRata = (a + b + c) / 3;

document.getElementById("demo").innerHTML =
  "Nilai rata-rata: " + rataRata;
</script>

</body>
</html>
```
### Contoh 2
```
<!DOCTYPE html>
<html>
<body>

<h2>Numbers</h2>
<p id="demo"></p>

<script>
let a = "100";
let b = 25;

let hasil = Number(a) + b;

document.getElementById("demo").innerHTML =
  "Hasil penjumlahan: " + hasil;

</script>

</body>
</html>
```
### Contoh 3
```
<!DOCTYPE html>
<html>
<body>

<h2>Numbers</h2>
<p id="demo"></p>

<script>
let harga = 12500.567;

let hasil = harga.toFixed(2);

document.getElementById("demo").innerHTML =
  "Harga: " + hasil;

</script>

</body>
</html>
```
###  Contoh 4
```
<!DOCTYPE html>
<html>
<body>

<h2>Numbers</h2>
<p id="demo"></p>

<script>
let a = 175;
let b = 4;

let sisa = a % b;

document.getElementById("demo").innerHTML =
  "Sisa pembagian: " + sisa;

</script>

</body>
</html>
```
### Contoh 5
```
<!DOCTYPE html>
<html>
<body>

<h2>Numbers</h2>
<p id="demo"></p>

<script>
let angka = 0.7;

let hasil = Number.isInteger(angka);

document.getElementById("demo").innerHTML =
  "Apakah bilangan bulat? " + hasil;

</script>

</body>
</html>
```

## Security and Privacy
Contoh di atas memakai nilai yang ditulis langsung di kode. Jika nilainya berasal dari pengguna, periksa dulu dengan Number.isFinite() dan gunakan textContent, bukan innerHTML, untuk menampilkan teks masukan.

## Technical Summary
Number() menghasilkan NaN jika teks tidak dapat diubah menjadi angka.
Operator + menggabungkan teks jika salah satu nilainya string, sehingga nilai teks perlu diubah dulu.
toFixed() mengembalikan string, bukan angka.

## Specifications
| Komponen | Spesifikasi |
|---|---|
| Bahasa | HTML dan JavaScript |
| Standar bahasa | ECMAScript |
| Tipe data utama | Number dan String |
| Elemen keluaran | Elemen dengan `id="demo"` |

## Compatibility
| Fitur | Chrome | Firefox | Safari | Edge | Internet Explorer |
|---|---|---|---|---|---|
| `Number()` | Ya | Ya | Ya | Ya | Ya |
| `toFixed()` | Ya | Ya | Ya | Ya | Ya |
| `Number.isInteger()` | Ya | Ya | Ya | Ya | Tidak |
| `%` | Ya | Ya | Ya | Ya | Ya |

## Reference
* W3Schools. (n.d.). JavaScript numbers code challenge. https://www.w3schools.com/js/js_challenges_numbers.asp
