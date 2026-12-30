---
date: 2026-12-30T18:02:00+07:00
title: "Angka di JavaScript (JavaScript Numbers)"
group: "JavaScript"
sorts: 1
terms: "programming, JavaScript, numbers, floating-point, IEEE 754, NaN, Infinity, Number, numeric conversion"
owner: "Maulana Malik Ibrahim"
description: "An explanation of JavaScript number types, floating-point numbers, numerical precision, arithmetic operations, NaN, Infinity, number base conversion, and the Number object."
---

# Angka di JavaScript (*JavaScript Numbers*)

## General

JavaScript menggunakan satu tipe data angka utama, yaitu `Number`. Tipe ini menggunakan format *floating-point* 64-bit presisi ganda berdasarkan standar IEEE 754.

Tipe `Number` digunakan untuk merepresentasikan bilangan bulat, bilangan desimal, dan angka dalam notasi ilmiah. Berbeda dengan beberapa bahasa pemrograman lain, JavaScript tidak memiliki tipe angka terpisah seperti `int`, `float`, atau `double` untuk penggunaan numerik biasa.

### 1. Tipe Angka (*Number Type*)

Semua angka biasa dalam JavaScript menggunakan tipe `Number`, baik bilangan bulat maupun desimal.

Contoh:

```javascript
let a = 100;
let b = 10.5;
let c = 123e5;

console.log(a, b, c);
```

Output:

```text
100 10.5 12300000
```

Notasi `123e5` berarti 123 dikalikan dengan 10 pangkat 5.

### 2. Format IEEE 754

JavaScript menggunakan format *double-precision floating-point* 64-bit yang terdiri dari:

- 1 bit tanda (*sign*): menentukan positif atau negatif.
- 11 bit eksponen (*exponent*): menentukan skala angka.
- 52 bit fraksi (*fraction* atau *significand field*): menyimpan bagian presisi angka.

Format ini memungkinkan JavaScript menangani angka dalam rentang yang sangat luas, tetapi beberapa angka desimal tidak dapat direpresentasikan secara tepat.

### 3. Presisi Angka (*Number Precision*)

JavaScript memiliki batas presisi dalam merepresentasikan angka.

Beberapa hal yang perlu diperhatikan:

- Bilangan bulat aman (*safe integer*) berada pada rentang `-(2^53 - 1)` hingga `2^53 - 1`.
- Nilai maksimum bilangan bulat aman adalah `9007199254740991`.
- Angka desimal menggunakan representasi biner sehingga beberapa nilai tidak dapat disimpan secara tepat.
- Presisi angka desimal umumnya berkisar hingga sekitar 15–17 digit signifikan.

Contoh:

```javascript
console.log(0.2 + 0.1);
console.log(Number.MAX_SAFE_INTEGER);
```

Output:

```text
0.30000000000000004
9007199254740991
```

Hasil penjumlahan desimal tersebut menunjukkan keterbatasan representasi *floating-point*.

### 4. Operasi Aritmetika

JavaScript menyediakan beberapa operator untuk melakukan operasi matematika.

| Operator | Fungsi | Contoh |
|---|---|---|
| `+` | Penjumlahan atau penggabungan string | `10 + 5` |
| `-` | Pengurangan | `10 - 5` |
| `*` | Perkalian | `10 * 5` |
| `/` | Pembagian | `10 / 5` |
| `%` | Sisa pembagian | `10 % 3` |
| `**` | Perpangkatan | `2 ** 3` |

Operator `+` memiliki perilaku khusus karena dapat digunakan untuk menjumlahkan angka maupun menggabungkan string.

Contoh:

```javascript
console.log(10 + 20);
console.log("10" + "20");
console.log("10" - "5");
```

Output:

```text
30
1020
5
```

Operator `-`, `*`, dan `/` dapat mengubah string numerik menjadi angka secara otomatis.

### 5. Perbedaan Operator `+` dan Penggabungan String

Operator `+` dapat melakukan penjumlahan atau penggabungan string. Hasilnya bergantung pada tipe data dan urutan evaluasi ekspresi.

Contoh:

```javascript
console.log(10 + 20 + "30");
console.log("10" + 20 + 30);
```

Output:

```text
3030
102030
```

Pada contoh pertama, `10 + 20` dihitung terlebih dahulu sehingga menghasilkan `30`, kemudian digabungkan dengan string `"30"`.

Pada contoh kedua, penggabungan string terjadi sejak operasi pertama.

### 6. Nilai Khusus: NaN

`NaN` merupakan singkatan dari *Not-a-Number*. Nilai ini digunakan untuk menunjukkan hasil operasi numerik yang tidak valid.

Meskipun namanya berarti bukan angka, `typeof NaN` tetap menghasilkan `"number"`.

Contoh:

```javascript
let result = 100 / "Apple";

console.log(result);
console.log(typeof result);
```

Output:

```text
NaN
number
```

Untuk memeriksa nilai `NaN`, JavaScript menyediakan:

- `isNaN()`: memeriksa apakah suatu nilai menghasilkan `NaN` setelah konversi ke angka.
- `Number.isNaN()`: memeriksa apakah nilai tersebut benar-benar bertipe angka `NaN` tanpa melakukan konversi otomatis.

### 7. Nilai Infinity

`Infinity` merupakan nilai khusus yang menunjukkan angka tak terhingga. Nilai ini dapat muncul ketika angka positif dibagi dengan nol.

Contoh:

```javascript
console.log(2 / 0);
console.log(-2 / 0);
console.log(typeof Infinity);
```

Output:

```text
Infinity
-Infinity
number
```

JavaScript juga memiliki `-Infinity` untuk menunjukkan nilai tak terhingga negatif.

### 8. Sistem Bilangan dan Konversi Basis

JavaScript mendukung beberapa sistem penulisan angka:

- Desimal: sistem bilangan basis 10.
- Heksadesimal: menggunakan awalan `0x`.
- Biner: menggunakan awalan `0b`.
- Oktal: menggunakan awalan `0o`.

Contoh:

```javascript
console.log(255);
console.log(0xff);
console.log(0b11111111);
console.log(0o377);
```

Output:

```text
255
255
255
255
```

Metode `toString(basis)` dapat digunakan untuk mengubah representasi angka ke basis tertentu.

Contoh:

```javascript
let number = 255;

console.log(number.toString(16));
console.log(number.toString(2));
```

Output:

```text
ff
11111111
```

### 9. Objek Number dan Nilai Primitif

JavaScript memiliki tipe primitif `number` dan objek pembungkus `Number`.

Penggunaan angka secara langsung menghasilkan nilai primitif. Sementara itu, `new Number()` menghasilkan objek.

Contoh:

```javascript
let a = 500;
let b = new Number(500);

console.log(typeof a);
console.log(typeof b);
```

Output:

```text
number
object
```

Penggunaan `new Number()` umumnya tidak disarankan karena dapat menimbulkan perbedaan perilaku ketika menggunakan operator perbandingan.

---

## Attribute

JavaScript menyediakan beberapa properti dan metode bawaan melalui objek `Number` untuk memeriksa, mengonversi, dan mengelola nilai angka.

### A. Number Properties

| Properti | Fungsi |
|---|---|
| `Number.MAX_VALUE` | Menampilkan nilai angka positif terbesar yang dapat direpresentasikan |
| `Number.MIN_VALUE` | Menampilkan nilai positif terkecil yang lebih besar dari nol |
| `Number.MAX_SAFE_INTEGER` | Menampilkan bilangan bulat aman terbesar |
| `Number.MIN_SAFE_INTEGER` | Menampilkan bilangan bulat aman terkecil |
| `Number.POSITIVE_INFINITY` | Menghasilkan nilai positif tak terhingga |
| `Number.NEGATIVE_INFINITY` | Menghasilkan nilai negatif tak terhingga |
| `Number.NaN` | Menghasilkan nilai `NaN` |

### B. Number Methods

| Metode | Fungsi |
|---|---|
| `Number.isNaN()` | Memeriksa apakah nilai merupakan `NaN` |
| `Number.isFinite()` | Memeriksa apakah nilai merupakan angka terbatas |
| `Number.isInteger()` | Memeriksa apakah nilai merupakan bilangan bulat |
| `Number.isSafeInteger()` | Memeriksa apakah nilai merupakan bilangan bulat aman |
| `Number.parseInt()` | Mengubah string menjadi bilangan bulat |
| `Number.parseFloat()` | Mengubah string menjadi angka desimal |
| `toFixed()` | Mengatur jumlah angka di belakang koma |
| `toPrecision()` | Mengatur jumlah digit signifikan |
| `toString()` | Mengubah angka menjadi string dengan basis tertentu |
| `toExponential()` | Mengubah angka menjadi notasi ilmiah |

---

## Example

### 1. Presisi Desimal dan Konversi Basis

Operasi desimal dapat mengalami ketidaktepatan karena representasi *floating-point*. Salah satu pendekatan sederhana untuk contoh angka tertentu adalah mengubah angka menjadi bilangan bulat sementara sebelum melakukan operasi.

**Code Snippet:**

```javascript
let x = (0.2 * 10 + 0.1 * 10) / 10;
let n = 255;

console.log(x, n.toString(16), n.toString(2));
```

**Output:**

```text
0.3 ff 11111111
```

### 2. Aturan `+` vs Operasi Numerik

Operator `+` dapat menggabungkan string, sedangkan operator pembagian dapat mengonversi string numerik menjadi angka.

**Code Snippet:**

```javascript
console.log(10 + 20 + "30");
console.log("100" / "10", "100" + "10");
```

**Output:**

```text
3030
10 10010
```

### 3. NaN dan `isNaN()`

`NaN` muncul ketika operasi numerik menghasilkan nilai yang tidak valid. Fungsi `isNaN()` digunakan untuk memeriksa nilai tersebut setelah konversi ke angka.

**Code Snippet:**

```javascript
let bad = 100 / "Apple";

console.log(bad, isNaN(bad), typeof bad);
```

**Output:**

```text
NaN true number
```

### 4. Infinity dari Pembagian Nol

Pembagian angka positif dengan nol menghasilkan `Infinity`, sedangkan angka negatif dengan nol menghasilkan `-Infinity`.

**Code Snippet:**

```javascript
console.log(2 / 0, -2 / 0, typeof (2 / 0));
```

**Output:**

```text
Infinity -Infinity number
```

### 5. Primitif vs `new Number()`

Nilai angka primitif dan objek `Number` memiliki perilaku berbeda ketika dibandingkan menggunakan operator `==` dan `===`.

**Code Snippet:**

```javascript
let a = 500;
let b = new Number(500);
let c = new Number(500);

console.log(a == b, a === b, b == c);
```

**Output:**

```text
true false false
```

Penjelasan:

- `a == b` menghasilkan `true` karena terjadi konversi tipe.
- `a === b` menghasilkan `false` karena tipe datanya berbeda.
- `b == c` menghasilkan `false` karena keduanya merupakan objek yang berbeda.

---

## Security and Privacy

Pengolahan angka dalam JavaScript perlu memperhatikan ketepatan perhitungan dan validasi data.

Beberapa hal yang perlu diperhatikan:

1. **Validasi input numerik:** Periksa data sebelum digunakan dalam operasi matematika.
2. **Periksa NaN dan Infinity:** Gunakan `Number.isNaN()` dan `Number.isFinite()` untuk memastikan hasil perhitungan sesuai kebutuhan.
3. **Perhatikan presisi:** Jangan mengandalkan `Number` untuk perhitungan yang membutuhkan presisi desimal mutlak, seperti beberapa perhitungan keuangan.
4. **Hindari perbandingan yang tidak tepat:** Gunakan `Number.isSafeInteger()` ketika aplikasi membutuhkan bilangan bulat yang aman.
5. **Hindari konversi tidak terkontrol:** Pastikan string yang dikonversi menjadi angka memiliki format yang sesuai.
6. **Gunakan metode yang tepat:** Untuk kebutuhan presisi desimal tinggi, pertimbangkan pendekatan desimal khusus atau pustaka yang memang dirancang untuk perhitungan tersebut.

---

## Technical Summary

| Aspek | Keterangan |
|---|---|
| Teknologi | JavaScript |
| Tipe angka utama | `Number` |
| Format | IEEE 754 double-precision |
| Ukuran representasi | 64-bit |
| Bilangan bulat | Didukung |
| Bilangan desimal | Didukung |
| Notasi ilmiah | Didukung |
| Presisi integer aman | Hingga 2^53 - 1 |
| Nilai khusus | `NaN`, `Infinity`, `-Infinity` |
| Konversi basis | `toString(basis)` |
| Pemeriksaan angka | `Number.isNaN()`, `Number.isFinite()` |
| Objek pembungkus | `Number` |
| Operator utama | `+`, `-`, `*`, `/`, `%`, `**` |

---

## Spesifications

Tipe angka JavaScript mengikuti standar ECMAScript yang mendefinisikan representasi numerik dan operasi matematika.

Spesifikasi yang berkaitan:

1. **ECMAScript Language Specification:** Menjelaskan tipe data `Number`, operasi numerik, dan objek bawaan `Number`.
2. **IEEE 754:** Menentukan standar representasi angka *floating-point* biner, termasuk format presisi ganda 64-bit.
3. **ECMAScript Number Objects:** Menjelaskan properti dan metode yang tersedia untuk mengelola nilai angka.

---

## Compability

Tipe data `Number` dan operasi numerik merupakan bagian mendasar dari JavaScript sehingga didukung secara luas oleh browser modern dan lingkungan JavaScript lainnya.

| Browser / Runtime | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |
| Node.js | Didukung |

Catatan: Perilaku dasar `Number`, `NaN`, dan `Infinity` didukung secara luas. Beberapa metode tambahan seperti `Number.isSafeInteger()` dan `Number.isNaN()` memerlukan lingkungan JavaScript yang mendukung ECMAScript modern.

---

## Reference

W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com
