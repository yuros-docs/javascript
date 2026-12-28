---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Conditions"
group: "JavaScript Conditions"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan percabangan di JavaScript beserta contohnya."
---
## General
Percabangan dipakai untuk menjalankan kode berdasarkan kondisi. `if` dijalankan kalau kondisinya benar, `else if` memeriksa kondisi lain, dan `else` dijalankan kalau tidak ada yang cocok.
Untuk dua pilihan yang singkat bisa dipakai ternary operator. Contoh latihannya: sapaan "Good morning" kalau `hour < 12`, "Good day" kalau `hour < 18`, selain itu "Good evening", lalu jenis hari "weekend" atau "workday" berdasarkan `isWeekend`.
## Attribute
| Bagian | Keterangan |
| --- | --- |
| `if` | menjalankan kode jika kondisi benar |
| `else if` | kondisi tambahan |
| `else` | pilihan terakhir |
| `? :` | ternary operator |
| `&&` | semua kondisi harus benar |
## Example
###  code 1
Harga Tiket Bioskop
```html
<!DOCTYPE html>
<html>
<body>
<p id="demo"></p>
<script>
  const age = 20;
  const isMember = true;

  let price;
  if (age < 12) {
    price = 25000;
  } else if (age < 60) {
    price = 40000;
  } else {
    price = 30000;
  }
  const status = isMember ? "member" : "non-member";
  document.getElementById("demo").textContent = `Rp${price} - ${status}`;
</script>
</body>
</html>
```
Output:
```
Rp40000 - member
```
###  code 2
Cek Kelulusan
```html
<p id="demo"></p>
<script>
  const nilai = 68;
  let hasil;
  if (nilai >= 75) {
    hasil = "Lulus";
  } else {
    hasil = "Remedial";
  }
  document.getElementById("demo").textContent = hasil;
</script>
```
Output:
```
Remedial
```
###  code 3
Ganjil atau Genap
```html
<p id="demo"></p>
<script>
  const angka = 7;
  const jenis = angka % 2 === 0 ? "genap" : "ganjil";

  document.getElementById("demo").textContent = angka + " adalah bilangan " + jenis;
</script>
```
Output:
```
7 adalah bilangan ganjil
```
###  code 4
Diskon Belanja
```html
<p id="demo"></p>
<script>
  let total = 120000;
  if (total >= 100000) {
    total = total - 10000;
  }
  document.getElementById("demo").textContent = "Total bayar: Rp" + total;
</script>
```
Output:
```
Total bayar: Rp110000
```
###  code 5
Cek Login
```html
<p id="demo"></p>
<script>
  const username = "fathimah";
  const sudahVerifikasi = true;
  let pesan = "Akses ditolak";
  if (username !== "" && sudahVerifikasi) {
    pesan = "Selamat datang, " + username;
  }
  document.getElementById("demo").textContent = pesan;
</script>
```
Output:
```
Selamat datang, fathimah
```
## Security and Privacy
- Pengecekan login di browser hanya contoh, pengecekan asli harus di server.
- Data dari pengguna perlu divalidasi.

## Technical Summary
Kondisi diperiksa dari atas ke bawah, dan hanya blok pertama yang cocok yang dijalankan.

## Spesifications
`if...else` dan conditional (ternary) operator didefinisikan dalam standar ECMAScript (ECMA-262).

## Compability
| Teknologi | Keterangan |
| --- | --- |
| Browser modern | didukung |
| Node.js | logikanya didukung, tetapi `document` tidak tersedia |

## Reference
- Mozilla. (n.d.). if...else. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/if...else
- W3Schools. (n.d.). JavaScript if else and else if. https://www.w3schools.com/js/js_if_else.asp
