---
date: 2026-12-29T09:00:00+07:00
title: "JavaScript Function Arguments"
group: "JavaScript Functions"
sorts: 42
terms: "programming"
owner: Mutiara Rengganis
description: "Pembahasan mengenai argumen pada fungsi JavaScript, disertai contoh kode dan hasilnya"
---

## General

Pada JavaScript, **parameter** merupakan nama yang dicantumkan ketika sebuah fungsi dibuat, sementara **argumen** merupakan nilai sebenarnya yang diberikan ketika fungsi tersebut dijalankan. Setiap argumen mengisi parameter sesuai dengan posisinya.

Beberapa kekeliruan yang sering muncul ialah menganggap parameter sama dengan argumen, salah menempatkan urutan nilai, serta tidak menyiapkan penanganan untuk argumen yang tidak diberikan.

## Attribute

| Istilah | Keterangan |
|---|---|
| Parameter | Nama wadah nilai yang ditulis pada definisi fungsi |
| Argumen | Nilai yang diberikan ketika fungsi dipanggil |
| `arguments` | Objek pada fungsi biasa yang memuat seluruh argumen |
| `arguments.length` | Banyaknya argumen yang diberikan |
| Default parameter | Nilai pengganti ketika argumen tidak diberikan atau bernilai `undefined` |
| Rest parameter (`...`) | Menghimpun argumen yang tersisa ke dalam array |

## Example

### Code Snippet 1: Parameter dan argumen

Pada contoh ini, `panjang` dan `lebar` berperan sebagai parameter, sedangkan angka `4` dan `5` merupakan argumennya.

```javascript
function luas(panjang, lebar) {
  return panjang * lebar;
}
console.log(luas(4, 5));
```

Output:

```text
20
```

### Code Snippet 2: Objek `arguments`

`arguments` adalah objek bawaan yang menyimpan seluruh nilai yang diberikan kepada fungsi, bahkan jika fungsi tersebut tidak memiliki parameter. Walaupun menyerupai array, objek ini bukan array sebenarnya dan tidak dimiliki oleh arrow function.

```javascript
function nilaiTertinggi() {
  let max = -Infinity;
  for (let i = 0; i < arguments.length; i++) {
    if (arguments[i] > max) max = arguments[i];
  }
  return max;
}
function total() {
  let jumlah = 0;
  for (let i = 0; i < arguments.length; i++) jumlah += arguments[i];
  return jumlah;
}
console.log(nilaiTertinggi(70, 95, 80));
console.log(total(70, 95, 80));
```

Output:

```text
95
245
```

### Code Snippet 3: Urutan argumen

Posisi argumen menentukan parameter mana yang akan menerima nilainya.

```javascript
function kurang(a, b) {
  return a - b;
}
console.log(kurang(10, 5));
console.log(kurang(5, 10));
```

Output:

```text
5
-5
```

### Code Snippet 4: Argumen berupa variabel

Nilai yang tersimpan dalam variabel juga dapat digunakan sebagai argumen.

```javascript
function kali(a, b) {
  return a * b;
}
const x = 5;
const y = 6;
console.log(kali(x, y));
```

Output:

```text
30
```

### Code Snippet 5: Tidak ada pemeriksaan tipe dan jumlah

Tipe data dan banyaknya argumen tidak diperiksa secara otomatis oleh JavaScript. Nilai yang melebihi jumlah parameter tidak ditampung oleh parameter mana pun, tetapi masih tersimpan dalam `arguments`.

```javascript
function tambah(a, b) {
  console.log(arguments.length);
  return a + b;
}
console.log(tambah("2", 3));
console.log(tambah(1, 2, 100));
```

Output:

```text
2
23
3
3
```

### Code Snippet 6: Argumen yang salah

Memberikan tipe data yang keliru dapat membuat hasil perhitungan menjadi tidak benar.

```javascript
function keCelsius(f) {
  return (5 / 9) * (f - 32);
}
console.log(keCelsius(212));
console.log(keCelsius("Budi"));
```

Output:

```text
100
NaN
```

### Code Snippet 7: Argumen yang kurang

Apabila suatu parameter tidak memperoleh argumen, nilainya adalah `undefined`.

```javascript
function kali(a, b) {
  console.log(b);
  return a * b;
}
console.log(kali(4));
```

Output:

```text
undefined
NaN
```

### Code Snippet 8: Nilai pengganti dan default parameter

Dahulu, pengecekan `undefined` dilakukan secara manual di dalam fungsi. Mulai ES2015, nilai bawaan bisa langsung ditetapkan pada daftar parameter.

```javascript
function caraLama(x, y) {
  if (y === undefined) y = 2;
  return x * y;
}
function caraBaru(x, y = 10) {
  return x + y;
}
console.log(caraLama(5));
console.log(caraBaru(5));
console.log(caraBaru(5, 1));
```

Output:

```text
10
15
6
```

### Code Snippet 9: Rest parameter

Dengan sintaks `...`, argumen yang jumlahnya tidak ditentukan dapat dihimpun menjadi sebuah array sebenarnya.

```javascript
function jumlahkan(...angka) {
  let hasil = 0;
  for (const n of angka) hasil += n;
  return hasil;
}
console.log(jumlahkan(4, 9, 16, 25));
```

Output:

```text
54
```

### Code Snippet 10: Pengiriman berdasarkan nilai (pass by value)

Yang diterima fungsi hanyalah salinan nilai, sehingga pengubahan parameter tidak memengaruhi variabel asal di luar fungsi.

```javascript
let skor = 50;
function ubah(n) {
  n = 100;
  return n;
}
console.log(ubah(skor));
console.log(skor);
```

Output:

```text
100
50
```

### Code Snippet 11: Objek sebagai argumen

Ketika objek diberikan sebagai argumen, fungsi memperoleh salinan referensinya. Akibatnya, perubahan pada properti ikut terlihat di luar, sedangkan penggantian objek secara keseluruhan tidak berpengaruh pada objek asal.

```javascript
const buku = { judul: "Katalog", stok: 1 };
function tambahStok(b) {
  b.stok = 5;
}
function ganti(b) {
  b = { judul: "Lain", stok: 0 };
}
tambahStok(buku);
ganti(buku);
console.log(buku.judul, buku.stok);
```

Output:

```text
Katalog 5
```

## Security and Privacy

- Periksa tipe serta batas nilai argumen, khususnya untuk masukan dari pengguna.
- Jika data asal tidak boleh berubah, salin objeknya terlebih dahulu sebelum melakukan modifikasi.
- Argumen yang memuat kata sandi, token, atau informasi pribadi tidak boleh ditampilkan di console maupun dicatat dalam log.
- Pemeriksaan di sisi browser masih bisa diakali, sehingga server wajib memvalidasi data kembali.

## Technical Summary

- Tipe dan banyaknya argumen tidak diperiksa otomatis oleh JavaScript.
- Parameter tanpa argumen dan tanpa nilai default akan bernilai `undefined`.
- Seluruh argumen diteruskan berdasarkan nilai; khusus objek, nilai yang disalin adalah referensinya.
- Dalam penulisan kode baru, rest parameter biasanya lebih nyaman dipakai dibandingkan `arguments`.

## Specifications

| Fitur | Spesifikasi |
|---|---|
| Parameter, argumen, objek `arguments` | Tersedia sejak edisi pertama ECMAScript |
| Default parameter | ECMAScript 2015 (ES6) |
| Rest parameter | ECMAScript 2015 (ES6) |

## Compatibility

Berikut versi paling awal yang mendukung setiap fitur:

| Teknologi | `arguments` | Default parameter | Rest parameter |
|---|---|---|---|
| Chrome | Didukung | 49 | 47 |
| Edge | Didukung | 14 | 12 |
| Firefox | Didukung | 15 | 15 |
| Safari | Didukung | 10 | 10 |
| Node.js | Didukung | 6 | 6 |
| Internet Explorer | Didukung | Tidak | Tidak |

## Reference

- Ecma International. (n.d.). *ECMAScript language specification*. https://tc39.es/ecma262/
- Mozilla. (n.d.-a). *Default parameters*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters
- Mozilla. (n.d.-b). *Rest parameters*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters
- W3Schools. (n.d.). *JavaScript function arguments*. https://www.w3schools.com/js/js_function_arguments.asp
