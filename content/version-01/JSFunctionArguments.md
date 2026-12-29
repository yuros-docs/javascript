---
date: 2026-12-29T09:00:00+07:00
title: "JavaScript Function Arguments"
group: "JavaScript Functions"
sorts: 42
terms: "progaming"
owner: Mutiara Rengganis
description: "Penjelasan argumen fungsi JavaScript beserta contoh kode dan output"
---

## General

Dalam JavaScript, **parameter** adalah nama yang ditulis saat fungsi didefinisikan, sedangkan **argumen** adalah nilai nyata yang dikirim saat fungsi dipanggil. Argumen dipasangkan dengan parameter berdasarkan urutannya.

Kesalahan yang umum terjadi adalah menyamakan parameter dengan argumen, tertukar urutan, dan lupa mengantisipasi argumen yang tidak dikirim.

## Attribute

| Istilah | Keterangan |
|---|---|
| Parameter | Nama penampung pada definisi fungsi |
| Argumen | Nilai yang dikirim saat pemanggilan |
| `arguments` | Objek berisi semua argumen pada fungsi biasa |
| `arguments.length` | Jumlah argumen yang dikirim |
| Default parameter | Nilai cadangan jika argumen kosong atau `undefined` |
| Rest parameter (`...`) | Mengumpulkan sisa argumen menjadi array |

## Example

### Code Snippet 1: Parameter dan argumen

`panjang` dan `lebar` adalah parameter, sedangkan `4` dan `5` adalah argumen.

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

Objek bawaan ini menampung semua argumen yang dikirim, walaupun fungsi tidak mendeklarasikan parameter. Bentuknya mirip array, tetapi bukan array asli. Objek ini tidak tersedia di arrow function.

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

Argumen mengisi parameter sesuai posisinya.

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

Isi variabel dapat dikirim sebagai argumen.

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

JavaScript tidak memeriksa tipe data maupun jumlah argumen. Argumen berlebih diabaikan oleh parameter, tetapi tetap tercatat di `arguments`.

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

Tipe data yang tidak sesuai dapat menghasilkan jawaban yang salah.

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

Parameter yang tidak mendapat argumen bernilai `undefined`.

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

Cara lama memeriksa `undefined` secara manual. Sejak ES2015, nilai default dapat ditulis langsung pada parameter.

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

Tanda `...` mengumpulkan argumen dalam jumlah bebas menjadi array asli.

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

Fungsi menerima salinan nilai. Mengganti nilai parameter tidak mengubah variabel di luar.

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

Yang disalin adalah referensi objek. Perubahan properti terlihat di luar fungsi, tetapi mengganti seluruh objek tidak.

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

- Validasi tipe dan rentang argumen, terutama jika nilainya berasal dari pengguna.
- Hindari mengubah objek yang diterima jika data aslinya harus tetap utuh. Buat salinannya terlebih dahulu.
- Jangan mencetak argumen berisi kata sandi, token, atau data pribadi ke console atau log.
- Validasi di browser dapat dilewati, jadi server tetap harus memeriksa ulang data.

## Technical Summary

- JavaScript tidak memeriksa tipe maupun jumlah argumen.
- Argumen yang kurang menjadi `undefined`.
- Semua argumen dikirim berdasarkan nilai. Untuk objek, nilai tersebut berupa referensi.
- Untuk kode baru, rest parameter umumnya lebih praktis daripada `arguments`.

## Specifications

| Fitur | Spesifikasi |
|---|---|
| Parameter, argumen, objek `arguments` | ECMAScript sejak edisi awal |
| Default parameter | ECMAScript 2015 (ES6) |
| Rest parameter | ECMAScript 2015 (ES6) |

## Compatibility

Versi minimum yang mendukung:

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
