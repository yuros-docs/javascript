---
date: 2026-12-27T09:00:00+07:00
title: "JavaScript Debugging Code Challenge"
group: "JavaScript"
sorts: 29
terms: "programming"
owner: Pasha Haikal Rabbaani
description: "A challenge to find and fix common bugs in JavaScript."
---

# Code Challenge

## Permasalahan

Tantangan ini menguji kemampuanmu dalam menemukan dan memperbaiki *bug* umum di JavaScript, seperti salah ketik (*typo*) nama variabel, kesalahan operator perbandingan (`=` vs `===`), konversi tipe data, dan pengecekan tipe dengan `typeof`.

Di dalam elemen `<script>`, lengkapi langkah-langkah berikut:
1. Perbaiki salah ketik nama variabel `mesage` menjadi `message` pada baris terakhir.
2. Ubah kondisi `if` menggunakan operator perbandingan ketat `===`.
3. Tambahkan tipe data dari `total` ke output menggunakan `typeof`.
4. Konversi *string* `shipping` menjadi angka menggunakan `Number()`.
5. Halaman harus menampilkan: `Correct total: 25 (number)`

```html
<!DOCTYPE html>
<html>
<body>

<h2>Debug the Total</h2>
<p id="demo"></p>

<script>
// This code has bugs. Follow the steps to fix them.
let price = 20;
let shipping = "5";
let total = price + shipping;

let message = "";
if (total = 25) {
  message = "Correct total";
} else {
  message = "Wrong total";
}

document.getElementById("demo").innerHTML = mesage + ": " + total;
</script>

</body>
</html>
```

## Solusi

```html
<!DOCTYPE html>
<html>
<body>

<h2>Debug the Total</h2>
<p id="demo"></p>

<script>
// This code has bugs. Follow the steps to fix them.
let price = 20;
let shipping = "5";
let total = price + Number(shipping);

let message = "";
if (total === 25) {
  message = "Correct total";
} else {
  message = "Wrong total";
}

document.getElementById("demo").innerHTML = message + ": " + total + " (" + typeof total + ")";
</script>

</body>
</html>
```

## Output

```text
Correct total: 25 (number)
```

## Referensi

- W3Schools. (n.d.). *JavaScript Debugging Code Challenge*. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_challenges_debugging.asp
