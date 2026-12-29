---
date: 2026-12-27 12:08:00 +0700
title: JavaScript Loops
group: JS TUtorial
sorts: 1
terms: Programming, javascript, loops, for loop, while loop, do while, break, continue
owner: Shofi Naqiyya Zahida
description: About loops in JavaScript using for, while, do while, break, and continue.
---
## General
JavaScript Loops adalah perulangan yang digunakan untuk menjalankan kode secara berulang kali selama kondisi tertentu masih terpenuhi. Dengan perulangan, kita tidak perlu menulis perintah yang sama berkali-kali.
## Attributes
### 1. For Loop
`for` digunakan untuk melakukan perulangan dengan jumlah yang sudah ditentukan.
Contoh:
```
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```
Output:
```
1
2
3
4
5
```
### 2. While Loop
`while` digunakan untuk mengulang kode selama kondisi masih bernilai benar (`true`).

Contoh:
```
let i = 1;

while (i <= 5) {
    console.log(i);
    i++;
}
```
Output:
```
1
2
3
4
5
```
### 3. Do While Loop
`do while` menjalankan kode terlebih dahulu, kemudian memeriksa kondisinya. Jadi, kode akan dijalankan minimal satu kali.

Contoh:
```
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 5);
```
Output:
```
1
2
3
4
5
```
### 4. Break
`break` digunakan untuk menghentikan perulangan sebelum selesai.

Contoh:
```
for (let i = 1; i <= 5; i++) {
    if (i == 3) {
        break;
    }
    console.log(i);
}
```
Output:
```
1
2
```
### 5. Continue

continue digunakan untuk melewati satu perulangan tertentu dan melanjutkan ke perulangan berikutnya.

Contoh:
```
for (let i = 1; i <= 5; i++) {
    if (i == 3) {
        continue;
    }
    console.log(i);
}
```
Output:
```
1
2
4
5
```
## Example
### Code snippet 1 - For Loop
```
for (let i = 1; i <= 3; i++) {
    console.log(i);
}
```
Output:
```
1
2
3
```
### Code snippet 2 - While Loop
```
let i = 1;

while (i <= 3) {
    console.log(i);
    i++;
}
```
Output:
```
1
2
3
```
### Code snippet 3 - Do While Loop
```
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 3);
```
Output:
```
1
2
3
```
### Code snippet 4 - Break
```
for (let i = 1; i <= 5; i++) {
    if (i == 3) break;
    console.log(i);
}
```
Output:
```
1
2
```
### Code snippet 5 - Continue
```
for (let i = 1; i <= 5; i++) {
    if (i == 3) continue;
    console.log(i);
}
```
Output:
```
1
2
4
5
```
## Security and Privacy
JavaScript Loops bukan fitur yang secara khusus dirancang untuk menangani keamanan maupun privasi. Meskipun demikian, terdapat beberapa aspek yang perlu diperhatikan ketika menerapkannya:

- Tentukan kondisi perulangan dengan benar untuk mencegah terjadinya infinite loop yang berpotensi mengganggu performa aplikasi.
- Batasi pemrosesan informasi sensitif dan hindari menampilkan data pribadi secara tidak diperlukan dalam proses perulangan.
- Lakukan validasi terhadap data sebelum data tersebut diproses oleh perulangan.
- Atur batas dan kondisi penghentian perulangan secara tepat agar penggunaan sumber daya sistem tidak berlebihan.
## Technical Summary
JavaScript Loops digunakan untuk menjalankan kode secara berulang berdasarkan kondisi tertentu. Jenis perulangan yang dibahas meliputi `for`, `while`, dan `do while`. Selain itu, terdapat `break` untuk menghentikan perulangan dan `continue` untuk melewati satu perulangan tertentu.
## Spesifications
- Programming Language: JavaScript sebagai bahasa pemrograman yang digunakan.
- Loop Statements: Mencakup struktur perulangan `for`, `while`, dan `do while`.
- Control Statements: Menggunakan `break` dan `continue` untuk mengatur alur perulangan.
- Condition: Memanfaatkan ekspresi Boolean sebagai dasar untuk menentukan apakah proses perulangan dilanjutkan atau dihentikan.
- Increment and Decrement: Menggunakan operator seperti `++` dan `--` untuk menambah atau mengurangi nilai variabel penghitung.
- Standard: Mengacu pada standar ECMAScript (ECMA-262).
## Compability
| Component       | Compatibility |
| :--------------- | :------------- |
| JavaScript      | Menyediakan struktur perulangan `for`, `while`, dan `do while` untuk menjalankan instruksi secara berulang. |
| ECMAScript      | Menjadi standar yang mengatur sintaks serta perilaku perulangan dan pernyataan kontrol dalam JavaScript. |
| Google Chrome   | Dapat mengeksekusi struktur perulangan JavaScript. |
| Mozilla Firefox | Mendukung penerapan berbagai jenis perulangan JavaScript. |
| Microsoft Edge  | Dapat menjalankan perintah perulangan yang tersedia dalam JavaScript. |
| Safari          | Mendukung eksekusi perulangan JavaScript. |
| Node.js         | Memungkinkan penggunaan struktur perulangan JavaScript dalam lingkungan runtime Node.js. |
| Web Browser     | Dapat menjalankan kode perulangan selama browser memiliki dukungan terhadap JavaScript. |
## Reference
W3Schools. (n.d.). _JavaScript loops_. [W3schools.](https://www.w3schools.com/js/js_loops.asp)

Mozilla. (n.d.). _Loops and iteration_. [MDN Web Docs.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)

Ecma International. (n.d.). _ECMAScript language specification_. [ECMA.](https://tc39.es/ecma262/)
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
