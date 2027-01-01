---
date: 2026-12-24T09:00:00+07:00
title: "JavaScript Math Object"
group: "JavaScript"
sorts: 103
terms: "programing"
owner: Insan Muliananda Hafiizh
description: "Guide to the built-in JavaScript Math object, mathematical constants, and numeric methods."
---

# JavaScript Math Reference

## General
Objek `Math` di JavaScript adalah objek bawaan (*built-in*) yang menyediakan berbagai konstanta dan metode untuk operasi matematika. Objek `Math` bersifat statis sehingga properti dan metodenya dipanggil langsung menggunakan `Math.<nama>` tanpa menggunakan konstruktor `new Math()`.

## Attributes
| Properti / Metode | Pengertian |
|---|---|
| `Math.E` | Bilangan Euler (sekitar `2.718281828459045`) |
| `Math.LN2` | Logaritma natural dari `2` (sekitar `0.6931471805599453`) |
| `Math.LN10` | Logaritma natural dari `10` (sekitar `2.302585092994046`) |
| `Math.LOG2E` | Logaritma basis 2 dari `E` (sekitar `1.4426950408889634`) |
| `Math.LOG10E` | Logaritma basis 10 dari `E` (sekitar `0.4342944819032518`) |
| `Math.PI` | Nilai Pi ($\pi$, sekitar `3.141592653589793`) |
| `Math.SQRT1_2` | Akar kuadrat dari `1/2` (sekitar `0.7071067811865476`) |
| `Math.SQRT2` | Akar kuadrat dari `2` (sekitar `1.4142135623730951`) |
| `Math.round(x)` | Membulatkan `x` ke bilangan bulat terdekat |
| `Math.ceil(x)` | Membulatkan `x` ke atas ke bilangan bulat terdekat |
| `Math.floor(x)` | Membulatkan `x` ke bawah ke bilangan bulat terdekat |
| `Math.trunc(x)` | Mengambil bagian bilangan bulat dari `x` tanpa desimal |
| `Math.sign(x)` | Mengembalikan tanda `x` (`1` positif, `-1` negatif, `0` nol) |
| `Math.pow(x, y)` | Mengembalikan nilai `x` pangkat `y` |
| `Math.sqrt(x)` | Mengembalikan akar kuadrat dari `x` |
| `Math.abs(x)` | Mengembalikan nilai absolut (positif) dari `x` |
| `Math.sin(x)` | Mengembalikan nilai sinus dari `x` (dalam radian) |
| `Math.cos(x)` | Mengembalikan nilai kosinus dari `x` (dalam radian) |
| `Math.tan(x)` | Mengembalikan nilai tangen dari `x` (dalam radian) |
| `Math.min(...)` | Mengembalikan angka terkecil dari daftar argumen |
| `Math.max(...)` | Mengembalikan angka terbesar dari daftar argumen |
| `Math.random()` | Menghasilkan angka acak antara `0` (inklusif) dan `1` (eksklusif) |
| `Math.log(x)` | Mengembalikan logaritma natural dari `x` |
| `Math.log2(x)` | Mengembalikan logaritma basis 2 dari `x` |
| `Math.log10(x)` | Mengembalikan logaritma basis 10 dari `x` |

## Examples

### Properti `Math` (Konstanta)
JavaScript menyediakan 8 konstanta matematika yang dapat diakses sebagai properti `Math`.

#### Contoh asli
```javascript
Math.E        // returns Euler's number
Math.PI       // returns PI
Math.SQRT2    // returns the square root of 2
Math.SQRT1_2  // returns the square root of 1/2
Math.LN2      // returns the natural logarithm of 2
Math.LN10     // returns the natural logarithm of 10
Math.LOG2E    // returns base 2 logarithm of E
Math.LOG10E   // returns base 10 logarithm of E
```

#### 5 contoh tambahan
**1.**
```javascript
const jariJari = 7;
const luasLingkaran = Math.PI * jariJari * jariJari;
console.log(luasLingkaran);
```

**2.**
```javascript
const diameter = 10;
const keliling = Math.PI * diameter;
console.log(keliling);
```

**3.**
```javascript
const sisi = 5;
const diagonal = sisi * Math.SQRT2;
console.log(diagonal);
```

**4.**
```javascript
console.log("Nilai E:", Math.E);
console.log("Logaritma natural 10:", Math.LN10);
```

**5.**
```javascript
const hasil = Math.LN2 + Math.LOG2E;
console.log(hasil);
```

---

### Metode Pembulatan (`Math.round`, `Math.ceil`, `Math.floor`, `Math.trunc`)
Metode ini digunakan untuk membulatkan bilangan desimal menjadi bilangan bulat.

#### Contoh asli
```javascript
Math.round(4.6); // 5
Math.ceil(4.4);  // 5
Math.floor(4.7); // 4
Math.trunc(4.9); // 4
```

#### 5 contoh tambahan
**1.**
```javascript
const harga = 15.6;
console.log(Math.round(harga));
```

**2.**
```javascript
const jumlahHalaman = 21 / 5;
console.log(Math.ceil(jumlahHalaman));
```

**3.**
```javascript
const nilaiUjian = 89.9;
console.log(Math.floor(nilaiUjian));
```

**4.**
```javascript
const suhu = -3.85;
console.log(Math.trunc(suhu));
```

**5.**
```javascript
const berat = 62.5;
console.log(Math.round(berat));
```


### Pangkat, Akar, dan Nilai Absolut (`Math.pow`, `Math.sqrt`, `Math.abs`)
Digunakan untuk menghitung perpangkatan, akar kuadrat, dan nilai mutlak.

#### Contoh asli
```javascript
Math.pow(8, 2);   // 64
Math.sqrt(64);    // 8
Math.abs(-4.7);   // 4.7
```

#### 5 contoh tambahan
**1.**
```javascript
const sisiKubus = 4;
const volume = Math.pow(sisiKubus, 3);
console.log(volume);
```

**2.**
```javascript
const luasPersegi = 81;
const panjangSisi = Math.sqrt(luasPersegi);
console.log(panjangSisi);
```

**3.**
```javascript
const selisih = 12 - 20;
console.log(Math.abs(selisih));
```

**4.**
```javascript
const a = 3;
const b = 4;
const sisiMiring = Math.sqrt(Math.pow(a, 2) + Math.pow(b, 2));
console.log(sisiMiring);
```

**5.**
```javascript
const suhuAwal = -15;
console.log(Math.abs(suhuAwal));
```

### Nilai Minimum, Maksimum, dan Acak (`Math.min`, `Math.max`, `Math.random`)
Digunakan untuk mencari nilai terkecil, terbesar, serta membuat angka acak.

#### Contoh asli
```javascript
Math.min(0, 150, 30, 20, -8, -200);
Math.max(0, 150, 30, 20, -8, -200);
Math.random(); 
```

#### 5 contoh tambahan
**1.**
```javascript
const nilaiTertinggi = Math.max(75, 88, 92, 60);
console.log(nilaiTertinggi);
```

**2.**
```javascript
const hargaTermurah = Math.min(25000, 18000, 32000);
console.log(hargaTermurah);
```

**3.**
```javascript
const angkaAcak = Math.random();
console.log(angkaAcak);
```

**4.**
```javascript
const dadu = Math.floor(Math.random() * 6) + 1;
console.log(dadu);
```

**5.**
```javascript
const daftarSkor = [45, 90, 67, 83];
console.log(Math.max(...daftarSkor));
```

## Security and Privacy
Objek `Math` berjalan secara lokal di memori dan tidak mengirim data ke server luar. Namun, `Math.random()` tidak aman secara kriptografis sehingga tidak boleh dipakai untuk membuat token keamanan, kata sandi, atau kode OTP sensitif.

## Technical Summary
`Math` adalah objek bawaan statis (bukan konstruktor) yang bekerja dengan standar angka *floating-point* 64-bit (IEEE 754) dan mengembalikan `NaN` jika argumen tidak valid sebagai angka.

## Specifications
Bagian dari standar ECMAScript (ES1 hingga versi modern). Fungsi trigonometri pada `Math` menerima input sudut dalam satuan radian.

## Compatibility
Didukung penuh di semua browser modern (Chrome, Firefox, Edge, Safari, Opera) serta lingkungan runtime JavaScript seperti Node.js dan Deno.

## References
W3Schools JavaScript Math Reference: https://www.w3schools.com/js/js_math_reference.asp