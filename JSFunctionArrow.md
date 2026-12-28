---
date: 2026-12-28T13:20:00+07:00
title: "JavaScript Arrow Function"
group: "JavaScript"
sorts: 1
terms: "programing"
owner: Sinta Nurjannah
description: "Panduan ringkas dan sederhana mengenai arrow function di JavaScript (ES6), termasuk sintaks singkat, implicit return, dan perilaku this."
---

## General
Arrow function adalah cara penulisan fungsi yang lebih ringkas di JavaScript (diperkenalkan sejak ES6). Alih-alih mengetik kata kunci `function`, kita menggunakan tanda panah (`=>`) untuk menghubungkan parameter dengan isi fungsi. Fitur ini sangat sering dipakai untuk fungsi pendek, *callback*, atau pengolahan data seperti `map`, `filter`, dan `reduce`.

## Attribute
- Sintaks Dasar: `(param1, param2) => ekspresi` atau `(param1, param2) => { /* blok kode */ }`
- Implicit Return: Jika isi fungsi hanya satu ekspresi tanpa kurung kurawal `{}`, hasilnya otomatis dikembalikan tanpa perlu menulis `return`.
- Parameter Tunggal: Tanda kurung di sekitar satu parameter bisa dihilangkan (misalnya `x => x * 2`).
- Binding `this`: Tidak memiliki `this` sendiri; mengikuti konteks `this` dari *scope* di sekitarnya (*lexical scoping*).
- Keterbatasan: Tidak bisa dipakai sebagai *constructor* (`new`) dan tidak memiliki objek `arguments` bawaan.

## Example
Berikut adalah lima contoh penerapan arrow function dalam kasus sederhana beserta outputnya.

### Contoh 1
Fungsi Penjumlahan dengan Implicit Return
```javascript
const tambah = (a, b) => a + b;
console.log(tambah(4, 6));
Output:
text
10
```

### Contoh 2
Satu Parameter Tanpa Tanda Kurung
```JavaScript
const sapa = nama => `Halo, ${nama}!`;
console.log(sapa("Rina"));
Output:
text
Halo, Rina!
```

### Contoh 3
Tanpa Parameter
```JavaScript
const salamPagi = () => "Selamat pagi";
console.log(salamPagi());
Output:
text
Selamat pagi
```

### Contoh 4
Blok Multi-Baris dengan return Eksplisit
```JavaScript
const hitungDiskon = (harga, persen) => {
  const potongan = harga * (persen / 100);
  return harga - potongan;
};
console.log(hitungDiskon(200000, 15));
Output:
text
170000
```

### Contoj 5
Callback pada Array map
```JavaScript
const angka = [1, 2, 3, 4];
const kuadrat = angka.map(n => n * n);
console.log(kuadrat);
Output:
text
[ 1, 4, 9, 16 ]
```

## Security and Privacy
- Hindari eval() atau Input Mentah: Jangan menyusun string kode arrow function dari input pengguna lalu mengeksekusinya secara dinamis karena membuka celah code injection (XSS).
- Konteks this di Event/Method: Karena arrow function tidak mengikat this secara dinamis, penggunaannya pada method objek atau event handler tertentu bisa mengarah ke konteks yang tidak diharapkan jika tidak berhati-hati.

## Technical Summary
Secara teknis, arrow function merupakan function expression yang mengikat lexical this saat dibuat, sehingga nilainya tidak berubah meski dipanggil dengan .call(), .apply(), atau .bind(). Selain itu, arrow function tidak memiliki properti internal [[Construct]] maupun properti .prototype, sehingga pemanggilan dengan new akan melempar TypeError.

## Spesifications
- Standar: ECMAScript 2015 (ES6) dan versi setelahnya.
- Tipe Nilai: Function (typeof fn === "function").
- Return Behavior: Implicit return untuk ekspresi tunggal; eksplisit return wajib jika memakai {} untuk mengembalikan nilai.
- Mengembalikan Objek Literal: Harus dibungkus tanda kurung ({ key: value }) agar {} tidak dianggap sebagai blok fungsi.

## Compability
|Teknologi / Browser	| Dukungan Minimum	| Keterangan |
| --- | --- | --- |
| Google Chrome |	Versi 45 |	Didukung penuh |
| Mozilla Firefox	| Versi 22	| Didukung penuh |
| Safari	| Versi 10 | Didukung penuh |
| Microsoft Edge |	Versi 12	| Didukung penuh |
| Node.js |	Versi 4.0.0	| Didukung penuh |

## Reference
W3Schools. (n.d.). *JavaScript Arrow Function*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/js/js_arrow_function.asp