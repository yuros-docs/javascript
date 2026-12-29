---
date: 2026-12-29Y19:04:00+07:00
title: "JavaScript Numbers Code Challenge"
group: "JavaScript"
sorts: 104 
terms: "programing"
owner: Annisa Salsabila
description: "Example of a JavaScript numbers code challenge"
---  

Intruksi  
Di dalam `<script>`, selesaikan langkah-langkah berikut:
1. Ubah nilai `a` menjadi angka dengan `Number()` dan tambahkan `b`. Simpan hasilnya di `sum`.
2. Bagi nilai `sum` dengan 2, lalu simpan hasilnya dalam variabel `half`
3. Gunakan `toFixed()` untuk membatasi nilai `half` menjadi 2 angka di belakang koma. Simpan hasilnya dalam variabel teks.
4. Tampilkan hasil perhitungan pada elemen HTML yang memiliki id="demo".
Halaman tersebut akan menampilkan hasil Sum: 15, half 7.50

## Example
### Contoh 1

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

### Contoh 2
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

### Contoh 3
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

###  Contoh 4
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

### Contoh 5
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

## Referensi
* W3Schools. (n.d.). JavaScript numbers code challenge. https://www.w3schools.com/js/js_challenges_numbers.asp
