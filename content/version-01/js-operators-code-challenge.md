---
date: 2026-12-29T08:57:00+07:00
title: "JavaScript Operators Challenge"
group: "javascript"
sorts: 1
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for the JavaScript Operators coding challenge covering arithmetic multiplication, += assignment, > comparison, and DOM output."
---

## General
Tantangan *Operators* pada JavaScript melatih penggunaan operator dasar di dalam elemen `<script>` untuk menghitung nilai awal `total` (`price * quantity`), menambahkan `5` menggunakan `+=`, menyimpan hasil perbandingan `total > 50` ke `isBig`, lalu menampilkan `Total: 65, big order: true` ke elemen dengan `id="demo"`.

## Attribute

| Atribut / Operator | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `let total` | Declaration | Mendeklarasikan variabel yang dapat diubah nilainya. |
| `*` | Arithmetic | Mengalikan dua operand (`price * quantity`). |
| `+=` | Assignment | Menambahkan nilai kanan ke variabel kiri (`total = total + 5`). |
| `>` | Comparison | Menghasilkan `true` jika nilai kiri lebih besar dari kanan. |
| `document.getElementById()` | DOM API | Mengambil elemen HTML berdasarkan nilai atribut `id`. |

## Example

### 1. Solusi Lengkap Tantangan Operators
Menghasilkan `Total: 65, big order: true` pada elemen `#demo`.

```html
<p id="demo"></p>
<script>
  const price = 15;
  const quantity = 4;
  let total = price * quantity;
  total += 5;
  const isBig = total > 50;
  document.getElementById("demo").textContent = `Total: ${total}, big order: ${isBig}`;
</script>
```

### 2. Perhitungan Awal dengan `let` dan `*`
Menginisialisasi `total` dari perkalian harga dan jumlah barang.

```javascript
const price = 15;
const quantity = 4;
let total = price * quantity;
console.log(total); // 60
```

### 3. Akumulasi dengan Operator `+=`
Menambahkan biaya tambahan ke nilai `total`.

```javascript
let total = 60;
total += 5;
console.log(total); // 65
```

### 4. Evaluasi Kondisi dengan `>`
Menentukan `isBig` berdasarkan ambang batas `50`.

```javascript
const total = 65;
const isBig = total > 50;
console.log(isBig); // true
```

### 5. Variasi Nilai di Bawah Ambang Batas
Contoh keluaran `false` ketika `total` tidak melebihi `50`.

```javascript
const price = 10;
const quantity = 3;
let total = price * quantity;
total += 5;
const isBig = total > 50;
console.log(`Total: ${total}, big order:${isBig}`); // Total: 35, big order: false
```

## Security and Privacy
Gunakan `textContent` (bukan `innerHTML`) saat menulis ke `#demo` untuk mencegah XSS bila nilai berasal dari input eksternal, serta pastikan `price` dan `quantity` sudah divalidasi sebagai angka.

## Technical Summary
Ekspresi `price * quantity` dievaluasi terlebih dahulu, diikuti mutasi `+=` pada `total`, lalu perbandingan `>` menghasilkan *boolean* yang diformat ke teks DOM.

## Spesifications
ECMAScript / JavaScript (`let`, `*`, `+=`, `>`) dan HTML DOM (`Document.getElementById`, `Node.textContent`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Mendukung operator dan API DOM standar. |
| Firefox / Safari | Didukung penuh | Perilaku evaluasi identik. |
| Node.js / Deno | Parsial | Operator inti didukung; `document` tidak tersedia tanpa DOM. |

## Reference
- W3Schools. (n.d.). *JavaScript Operators*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_operators.asp
- MDN Web Docs. (n.d.). *Expressions and operators*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators
