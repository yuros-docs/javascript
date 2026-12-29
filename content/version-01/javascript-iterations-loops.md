---
date: 2026-12-28T00:11:00+07:00
title: "JavaScript Loops"
group: "JavaScript"
sorts: 94
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide to loops in JavaScript, covering for, while, do...while, for...in, for...of, as well as other array methods"
---

## General

Perulangan (*loops*) dalam JavaScript digunakan untuk **mengeksekusi sebuah blok kode secara berulang-ulang** sebanyak beberapa kali. Perulangan sangat mendasar untuk tugas-tugas yang melibatkan iterasi nilai, iterasi struktur data, serta melakukan suatu tindakan berkali-kali.

## Attribute

Berikut adalah jenis-jenis perulangan utama di dalam JavaScript beserta cara kerjanya:

1. **The `for` Loop**
   Digunakan ketika jumlah iterasi (pengulangan) sudah diketahui. Terdiri dari tiga ekspresi:
   - **`exp1` (Initialization)**: dijalankan satu kali sebelum blok kode dieksekusi.
   - **`exp2` (Condition)**: mendefinisikan kondisi untuk mengeksekusi blok kode.
   - **`exp3` (Increment)**: dijalankan setiap kali blok kode selesai dieksekusi.

2. **The `while` Loop**
   Mengeksekusi blok kode selama kondisi yang ditentukan bernilai `true`. Jangan lupa untuk menaikkan nilai variabel yang digunakan dalam kondisi agar perulangan tidak berjalan selamanya (*infinite loop*) yang dapat membuat *browser* menjadi *crash*.

3. **The `do...while` Loop**
   Mirip dengan `while` loop, tetapi menjamin bahwa blok kode akan **dieksekusi setidaknya satu kali** sebelum kondisinya diperiksa (bahkan jika kondisinya bernilai `false`). Pastikan tetap menaikkan nilai variabel kondisi agar tidak terjadi *infinite loop*.

4. **The `for...in` Loop**
   Melakukan iterasi pada properti yang dapat dihitung (*enumerable properties*) dari sebuah objek. Umumnya digunakan untuk mengiterasi kunci (*keys*) suatu objek.

5. **The `for...of` Loop**
   Melakukan iterasi pada nilai-nilai dari objek yang dapat diiterasi (*iterable objects*) seperti *arrays*, *strings*, *Maps*, *Sets*, dan *NodeLists*. Variabel dapat dideklarasikan dengan `const`, `let`, atau `var`.

6. **Other Methods (Metode Lainnya)**
   Metode *array* seperti `forEach()`, `map()`, `filter()`, dan `reduce()` menyediakan cara alternatif yang lebih fungsional dan ringkas dibandingkan perulangan tradisional untuk mengiterasi dan memanipulasi elemen *array*.

## Example

Berikut adalah 5 contoh kode JavaScript yang mendemonstrasikan berbagai jenis perulangan beserta output-nya:

### code snipet 1

Perulangan `for` untuk menampilkan angka 0 hingga 4:

```javascript
let text = "";
for (let i = 0; i < 5; i++) {
  text += "The number is " + i + "\n";
}

console.log(text.trim());
```

**Output:**
```text
The number is 0
The number is 1
The number is 2
The number is 3
The number is 4
```

### code snipet 2

Perulangan `while` selama nilai `i` kurang dari 5:

```javascript
let text = "";
let i = 0;
while (i < 5) {
  text += "The number is " + i + "\n";
  i++;
}

console.log(text.trim());
```

**Output:**
```text
The number is 0
The number is 1
The number is 2
The number is 3
The number is 4
```

### code snipet 3

Perulangan `do...while` (berjalan minimal sekali meskipun kondisi awal `false`):

```javascript
let text = "";
let i = 10;
do {
  text += "The number is " + i;
  i++;
} while (i < 10);

console.log(text);
```

**Output:**
```text
The number is 10
```

### code snipet 4

Perulangan `for...in` untuk mengiterasi properti dari sebuah objek:

```javascript
const person = { fname: "John", lname: "Doe", age: 25 };

let text = "";
for (let x in person) {
  text += person[x] + " ";
}

console.log(text.trim());
```

**Output:**
```text
John Doe 25
```

### code snipet 5

Perulangan `for...of` untuk mengiterasi nilai dari sebuah *array*:

```javascript
const cars = ["BMW", "Volvo", "Mini"];

let text = "";
for (let x of cars) {
  text += x + " ";
}

console.log(text.trim());
```

**Output:**
```text
BMW Volvo Mini
```

## Security and Privacy

Pada perulangan `while` dan `do...while`, kelalaian dalam memperbarui (*increment/decrement*) variabel kondisi akan menciptakan perulangan tak terbatas (*infinite loop*). Hal ini dapat menghabiskan memori dan CPU secara drastis sehingga menyebabkan *browser* membeku atau *crash* (potensi *Denial of Service* di sisi klien).

## Technical Summary

JavaScript menyediakan beberapa mekanisme perulangan sesuai kebutuhan struktur data: `for` untuk jumlah iterasi pasti, `while` dan `do...while` berbasis kondisi logika, `for...in` untuk kunci properti objek, serta `for...of` untuk nilai objek *iterable*. Selain perulangan tradisional, metode bawaan *array* seperti `forEach()`, `map()`, `filter()`, dan `reduce()` sering dipilih untuk pendekatan yang lebih bersih.

## Spesifications

| Jenis Loop | Deskripsi |
| :--- | :--- |
| `for` | Mengiterasi nilai dan ekspresi |
| `while` | Mengiterasi selama kondisi bernilai `true` |
| `do...while` | Mengiterasi berdasarkan kondisi (eksekusi minimal 1 kali) |
| `for...in` | Mengiterasi properti (*keys*) dari sebuah *Object* |
| `for...of` | Mengiterasi nilai objek *iterable* (seperti *Array*) |
| `forEach()` | Mengiterasi setiap elemen di dalam *Array* |

## Compability

| Jenis Loop | Struktur Data / Target Utama | Eksekusi Minimal |
| :--- | :--- | :--- |
| `for` | Rentang angka / ekspresi | 0 kali (jika kondisi awal `false`) |
| `while` | Kondisi logika | 0 kali (jika kondisi awal `false`) |
| `do...while` | Kondisi logika | 1 kali (cek kondisi di akhir) |
| `for...in` | Properti *Object* | 0 kali (jika objek kosong) |
| `for...of` | *Array*, *String*, *Map*, *Set*, *NodeList* | 0 kali (jika *iterable* kosong) |

## Reference

- W3Schools. (n.d.). *JavaScript Loops*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_looping.asp
