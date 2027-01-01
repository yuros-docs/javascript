---
date: 2026-12-24T09:00:00+07:00
title: "JavaScript Array() Constructor"
group: "JavaScript"
sorts: 3
terms: "programing"
owner: Insan Muliananda Hafiizh
description: "Documentation on the JavaScript new Array() constructor, array literals, and common pitfalls with five additional examples."
---

# JavaScript Array() Constructor

## General
Konstruktor `new Array()` digunakan untuk membuat objek *array* di JavaScript. Selain `new Array()`, pemanggilan `Array()` tanpa `new` menghasilkan perilaku yang sama, tetapi penggunaan *array literal* (`[]`) lebih dianjurkan karena lebih ringkas, mudah dibaca, dan terhindar dari jebakan ketika melewatkan satu argumen angka.

## Attributes
| Sintaks / Konstruktor | Pengertian |
|---|---|
| `new Array()` | Membuat *array* kosong |
| `new Array(x)` | Membuat *array* dengan `x` slot kosong (*empty spots*) apabila `x` berupa angka |
| `new Array(elem1)` | Membuat *array* berisi satu elemen (misalnya ketika `elem1` berupa *string* seperti `"3"`) |
| `new Array(elem1, ..., elemN)` | Membuat *array* dengan beberapa elemen sesuai argumen yang diberikan |
| `Array(...)` | Pemanggilan fungsi konstruktor tanpa kata kunci `new` dengan hasil yang sama |
| `[...]` | *Array literal* yang disarankan untuk membuat *array* secara langsung dan aman |

## Examples

### Sintaks Dasar `new Array()`
Contoh sintaks konstruktor `new Array()` untuk membuat *array* kosong, *array* dengan slot kosong, satu elemen *string*, atau beberapa elemen.

#### Contoh asli
```javascript
new Array()
new Array(3)
new Array("3")
new Array("Saab", "Volvo", "BMW")
```

#### 5 contoh tambahan
**1.**
```javascript
new Array()
new Array(2)
new Array("2")
new Array("Apel", "Jeruk", "Mangga")
```

**2.**
```javascript
new Array()
new Array(4)
new Array("4")
new Array("Senin", "Selasa", "Rabu")
```

**3.**
```javascript
new Array()
new Array(5)
new Array("5")
new Array("Merah", "Kuning", "Hijau")
```

**4.**
```javascript
new Array()
new Array(1)
new Array("1")
new Array("Buku", "Pensil", "Penghapus")
```

**5.**
```javascript
new Array()
new Array(6)
new Array("6")
new Array("Jakarta", "Bandung", "Surabaya")
```

### Sintaks Dasar `Array()` (Tanpa `new`)
Pemanggilan `Array()` tanpa kata kunci `new` melakukan hal yang sama dengan `new Array()`.

#### Contoh asli
```javascript
Array()
Array(3)
Array("3")
Array("Saab", "Volvo", "BMW")
```

#### 5 contoh tambahan
**1.**
```javascript
Array()
Array(2)
Array("2")
Array("Nasi", "Mie", "Roti")
```

**2.**
```javascript
Array()
Array(3)
Array("3")
Array("Kucing", "Anjing", "Burung")
```

**3.**
```javascript
Array()
Array(4)
Array("4")
Array("Teh", "Kopi", "Susu")
```

**4.**
```javascript
Array()
Array(5)
Array("5")
Array("Pagi", "Siang", "Malam")
```

**5.**
```javascript
Array()
Array(2)
Array("2")
Array("Meja", "Kursi", "Lemari")
```

### Perbandingan `new Array()` dan Array Literal `[]`
Membuat *array* kosong maupun *array* dengan beberapa nilai dapat dilakukan dengan `new Array()` atau tanda kurung siku `[]`.

#### Contoh asli (Array Kosong)
```javascript
const points = new Array();
const points = [];
```

#### 5 contoh tambahan
**1.**
```javascript
const nilai = new Array();
const nilai = [];
```

**2.**
```javascript
const daftar = new Array();
const daftar = [];
```

**3.**
```javascript
const buah = new Array();
const buah = [];
```

**4.**
```javascript
const siswa = new Array();
const siswa = [];
```

**5.**
```javascript
const warna = new Array();
const warna = [];
```

#### Contoh asli (Array dengan Enam Angka)
```javascript
const points = new Array(40, 100, 1, 5, 25, 10);
const points = [40, 100, 1, 5, 25, 10];
```

#### 5 contoh tambahan
**1.**
```javascript
const angka = new Array(10, 20, 30, 40, 50, 60);
const angka = [10, 20, 30, 40, 50, 60];
```

**2.**
```javascript
const skor = new Array(75, 80, 85, 90, 95, 100);
const skor = [75, 80, 85, 90, 95, 100];
```

**3.**
```javascript
const harga = new Array(5, 10, 15, 20, 25, 30);
const harga = [5, 10, 15, 20, 25, 30];
```

**4.**
```javascript
const jumlah = new Array(2, 4, 6, 8, 10, 12);
const jumlah = [2, 4, 6, 8, 10, 12];
```

**5.**
```javascript
const hariKe = new Array(1, 2, 3, 4, 5, 6);
const hariKe = [1, 2, 3, 4, 5, 6];
```

### Hasil Tak Terduga dari Kata Kunci `new`
Jumlah dan tipe argumen pada `new Array(...)` memengaruhi hasil *array* yang terbentuk, terutama ketika hanya satu angka yang diberikan.

#### Contoh asli (Tiga Elemen)
```javascript
// Create an array with three elements:
const points = new Array(40, 100, 1);
```

#### 5 contoh tambahan
**1.**
```javascript
// Membuat array dengan tiga elemen:
const nilai = new Array(80, 85, 90);
```

**2.**
```javascript
// Membuat array dengan tiga elemen:
const angka = new Array(10, 20, 30);
```

**3.**
```javascript
// Membuat array dengan tiga elemen:
const umur = new Array(15, 16, 17);
```

**4.**
```javascript
// Membuat array dengan tiga elemen:
const berat = new Array(45, 50, 55);
```

**5.**
```javascript
// Membuat array dengan tiga elemen:
const poin = new Array(5, 15, 25);
```

#### Contoh asli (Dua Elemen)
```javascript
// Create an array with two elements:
const points = new Array(40, 100);
```

#### 5 contoh tambahan
**1.**
```javascript
// Membuat array dengan dua elemen:
const nilai = new Array(75, 95);
```

**2.**
```javascript
// Membuat array dengan dua elemen:
const angka = new Array(12, 24);
```

**3.**
```javascript
// Membuat array dengan dua elemen:
const suhu = new Array(26, 30);
```

**4.**
```javascript
// Membuat array dengan dua elemen:
const jarak = new Array(5, 10);
```

**5.**
```javascript
// Membuat array dengan dua elemen:
const jam = new Array(8, 16);
```

#### Contoh asli (Satu Argumen Angka)
```javascript
// Create an array with one element ???
const points = new Array(40);
```

#### 5 contoh tambahan
**1.**
```javascript
// Membuat array dengan 5 slot kosong (bukan angka 5):
const nilai = new Array(5);
```

**2.*
```javascript
// Membuat array dengan 3 slot kosong (bukan angka 3):
const angka = new Array(3);
```

**3.*
```javascript
// Membuat array dengan 10 slot kosong (bukan angka 10):
const kursi = new Array(10);
```

**4.**
```javascript
// Membuat array dengan 7 slot kosong (bukan angka 7):
const hari = new Array(7);
```

**5.**
```javascript
// Membuat array dengan 2 slot kosong (bukan angka 2):
const kotak = new Array(2);
```

### Kesalahan Umum: `[40]` vs `new Array(40)`
Penulisan `[40]` membuat *array* berisi satu elemen bernilai `40`, sedangkan `new Array(40)` membuat *array* dengan panjang `40` slot kosong.

#### Contoh asli (Perbandingan `[40]` dan `new Array(40)`)
```javascript
const points = [40];
```

```javascript
const points = new Array(40);
```

#### 5 contoh tambahan
**1.**
```javascript
const angka = [10];
const slotKosong = new Array(10);
```

**2.**
```javascript
const nilai = [85];
const slotNilai = new Array(85);
```

**3.**
```javascript
const jumlah = [3];
const slotJumlah = new Array(3);
```

**4.**
```javascript
const poin = [25];
const slotPoin = new Array(25);
```

**5.**
```javascript
const stok = [12];
const slotStok = new Array(12);
```

#### Contoh asli (Satu Elemen vs Empat Puluh Slot Kosong)

```javascript
// Create an array with one element:
const points = [40];
```

```javascript
// Create an array with 40 empty elements:
const points = new Array(40);
```

#### 5 contoh tambahan
**1.**
```javascript
// Membuat array dengan satu elemen:
const angka = [5];

// Membuat array dengan 5 slot kosong:
const slotAngka = new Array(5);
```

**2.**
```javascript
// Membuat array dengan satu elemen:
const skor = [100];

// Membuat array dengan 100 slot kosong:
const slotSkor = new Array(100);
```

**3.**
```javascript
// Membuat array dengan satu elemen:
const usia = [17];

// Membuat array dengan 17 slot kosong:
const slotUsia = new Array(17);
```

**4.**
```javascript
// Membuat array dengan satu elemen:
const kode = [8];

// Membuat array dengan 8 slot kosong:
const slotKode = new Array(8);
```

**5.**
```javascript
// Membuat array dengan satu elemen:
const berat = [50];

// Membuat array dengan 50 slot kosong:
const slotBerat = new Array(50);
```

### Array Literal (Cara yang Disarankan)
Cara yang disarankan untuk membuat *array* di JavaScript adalah menggunakan *array literal* (`[]`).

#### Contoh asli
```javascript
const cars = ["Saab", "Volvo", "BMW"];
```

#### 5 contoh tambahan
**1.**
```javascript
const buah = ["Apel", "Jeruk", "Mangga"];
```

**2.**
```javascript
const warna = ["Merah", "Biru", "Hijau"];
```

**3.**
```javascript
const hari = ["Senin", "Selasa", "Rabu"];
```

**4.**
```javascript
const hewan = ["Kucing", "Kelinci", "Burung"];
```

**5.**
```javascript
const kota = ["Jakarta", "Bandung", "Yogyakarta"];
```

## Security and Privacy
Tidak terdapat dampak langsung terhadap keamanan atau privasi pada contoh pembuatan *array* ini. Namun, jika ukuran *array* pada `new Array(n)` berasal dari masukan pengguna tanpa batas validasi, nilai yang terlalu besar dapat memicu konsumsi memori berlebih atau kesalahan *runtime* (*RangeError*).

## Technical Summary
Konstruktor `new Array(length)` dengan satu argumen numerik non-negatif membuat *sparse array* dengan properti `.length` sesuai angka tersebut tanpa mengisi elemennya, sedangkan *array literal* (`[]`) langsung mendefinisikan elemen secara eksplisit dan lebih konsisten.

## Specifications
Konstruktor bawaan `Array` dan sintaks *array literal* pada standar bahasa pemrograman JavaScript (ECMAScript).

## Compatibility
Didukung oleh seluruh peramban web dan lingkungan eksekusi JavaScript sejak versi awal ECMAScript.

## References
W3Schools JavaScript new Array() Constructor: https://www.w3schools.com/js/js_array_constructor.asp