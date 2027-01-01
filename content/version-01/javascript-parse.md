---
date: 2027-01-01T13:06:00+07:00
title: "JSON.parse() di JavaScript (JavaScript JSON Parse)"
group: "JavaScript"
sorts: 2
terms: "javascript, json, json parse, parsing, reviver, object, array, syntaxerror, data conversion"
owner: "Maulana Malik Ibrahim"
description: "Learning the JSON.parse() method in JavaScript to convert JSON text into JavaScript values, use the reviver parameter, and handle errors caused by invalid JSON."
---

# JSON.parse() di JavaScript (*JavaScript JSON Parse*)

`JSON.parse()` adalah metode JavaScript yang digunakan untuk mengubah teks berformat JSON menjadi nilai JavaScript. Nilai yang dihasilkan dapat berupa objek, array, string, angka, boolean, atau `null`.

Metode ini sering digunakan untuk mengolah data yang diterima dari server atau data yang disimpan dalam bentuk teks JSON.

`JSON.parse()` memiliki dua parameter, yaitu `text` dan `reviver`. Parameter `text` berisi teks JSON yang akan diproses, sedangkan `reviver` merupakan fungsi opsional yang digunakan untuk mengubah atau menghapus nilai selama proses parsing.

Jika teks yang diberikan bukan JSON yang valid, JavaScript akan menghasilkan `SyntaxError`. Oleh karena itu, proses parsing sebaiknya ditangani menggunakan `try...catch` ketika data berasal dari sumber eksternal.

## General

### 1. Pengertian JSON.parse()

`JSON.parse()` merupakan metode bawaan JavaScript yang digunakan untuk mengubah teks JSON menjadi nilai JavaScript.

Sintaks:

```js
JSON.parse(text, reviver);
```

Keterangan:
- `text`: teks yang berisi data JSON valid.
- `reviver`: fungsi opsional untuk mengubah atau menghapus nilai selama proses parsing.

Contoh:

```js
const text = '{"nama":"Budi","umur":20}';

const obj = JSON.parse(text);

console.log(obj.nama);
console.log(obj.umur);
```

**Output:**

```text
Budi
20
```

Setelah diproses, teks JSON berubah menjadi objek JavaScript sehingga propertinya dapat diakses menggunakan notasi titik.

### 2. Jenis Nilai yang Dapat Diproses

`JSON.parse()` dapat menghasilkan beberapa jenis nilai JavaScript berdasarkan isi teks JSON.

| Jenis Data | Contoh JSON | Hasil JavaScript |
|---|---|---|
| Object | `{"nama":"Budi"}` | Objek |
| Array | `["Kotlin","Rust"]` | Array |
| String | `"halo"` | String |
| Number | `42` | Number |
| Boolean | `true` | Boolean |
| Null | `null` | `null` |

Contoh:

```js
const nama = JSON.parse('"Budi"');
const umur = JSON.parse("20");
const aktif = JSON.parse("true");

console.log(nama, typeof nama);
console.log(umur, typeof umur);
console.log(aktif, typeof aktif);
```

**Output:**

```text
Budi string
20 number
true boolean
```

### 3. Menggunakan Parameter Reviver

Parameter `reviver` merupakan fungsi opsional yang dijalankan pada setiap pasangan properti dan nilai selama proses parsing.

Fungsi ini menerima dua parameter:
- `key`: nama properti yang sedang diproses.
- `value`: nilai dari properti tersebut.

Reviver dapat mengubah nilai atau menghapus properti dengan mengembalikan `undefined`.

Contoh:

```js
const text = '{"umur":"25"}';

const data = JSON.parse(text, (key, value) => {
  if (key === "umur") {
    return Number(value);
  }

  return value;
});

console.log(data.umur);
console.log(typeof data.umur);
```

**Output:**

```text
25
number
```

Nilai `"25"` yang awalnya berupa string berhasil diubah menjadi angka `25`.

### 4. Mengubah String Tanggal Menjadi Date

JSON tidak memiliki tipe data tanggal khusus. Oleh karena itu, tanggal biasanya dikirim dalam bentuk string.

Parameter `reviver` dapat digunakan untuk mengubah string tanggal menjadi objek `Date`.

Contoh:

```js
const text = '{"tanggal":"2026-12-27T10:00:00.000Z"}';

const data = JSON.parse(text, (key, value) => {
  if (key === "tanggal") {
    return new Date(value);
  }

  return value;
});

console.log(data.tanggal instanceof Date);
```

**Output:**

```text
true
```

Nilai tanggal berhasil diubah menjadi objek `Date` sehingga dapat digunakan dengan metode tanggal JavaScript.

### 5. Menangani JSON Tidak Valid

Teks yang diberikan kepada `JSON.parse()` harus mengikuti aturan sintaks JSON.

Contoh JSON yang tidak valid:

```js
{nama:'Budi'}
```

Kesalahan tersebut terjadi karena nama properti dan nilai string harus menggunakan tanda kutip ganda.

Jika JSON tidak valid, JavaScript menghasilkan `SyntaxError`.

Gunakan `try...catch` untuk menangani kesalahan tersebut.

Contoh:

```js
try {
  const data = JSON.parse("{nama:'Budi'}");
  console.log(data);
} catch (error) {
  console.log(error.name);
}
```

**Output:**

```text
SyntaxError
```

Dengan `try...catch`, program dapat menangani kesalahan parsing tanpa langsung menghentikan seluruh alur program.

### 6. Perbedaan JSON.parse() dan JSON.stringify()

Kedua metode ini memiliki fungsi yang berlawanan.

| Metode | Fungsi | Hasil |
|---|---|---|
| `JSON.parse()` | Mengubah teks JSON menjadi nilai JavaScript. | Object, Array, String, Number, Boolean, atau `null`. |
| `JSON.stringify()` | Mengubah nilai JavaScript menjadi teks JSON. | String JSON. |

Contoh:

```js
const text = '{"nama":"Budi","umur":20}';

const obj = JSON.parse(text);

const json = JSON.stringify(obj);

console.log(typeof obj);
console.log(typeof json);
```

**Output:**

```text
object
string
```

`JSON.parse()` menghasilkan objek JavaScript, sedangkan `JSON.stringify()` menghasilkan teks JSON dalam bentuk string.

## Attribute

| Parameter / Properti | Fungsi |
|---|---|
| `text` | Teks JSON yang akan diubah menjadi nilai JavaScript. |
| `reviver` | Fungsi opsional untuk mengubah atau menghapus nilai selama parsing. |
| `key` | Nama properti yang sedang diproses oleh fungsi reviver. |
| `value` | Nilai dari properti yang sedang diproses. |
| `Number()` | Mengubah nilai yang sesuai menjadi angka. |
| `Date()` | Membuat objek tanggal berdasarkan nilai yang diberikan. |
| `try...catch` | Menangani kesalahan ketika proses parsing gagal. |
| `SyntaxError` | Jenis kesalahan ketika teks JSON tidak memiliki sintaks yang valid. |

## Example

### 1. Parse Objek JSON

`JSON.parse()` dapat digunakan untuk mengubah teks JSON menjadi objek JavaScript. Setelah itu, properti objek dapat diakses menggunakan notasi titik.

**Code Snippet:**

```js
const obj = JSON.parse('{"nama":"Budi","umur":20}');

console.log(obj.nama, obj.umur);
```

**Output:**

```text
Budi 20
```

Teks JSON berhasil diubah menjadi objek dengan properti `nama` dan `umur`.

### 2. Parse Array JSON

Selain objek, `JSON.parse()` juga dapat mengubah teks JSON berbentuk array menjadi array JavaScript.

**Code Snippet:**

```js
const arr = JSON.parse('["Kotlin","Rust","JS"]');

console.log(arr[0], arr.length);
```

**Output:**

```text
Kotlin 3
```

`arr[0]` menghasilkan `"Kotlin"` karena indeks array dimulai dari `0`, sedangkan `arr.length` menghasilkan `3` karena terdapat tiga elemen.

### 3. Parse Nilai Primitif JSON

`JSON.parse()` tidak hanya memproses objek dan array, tetapi juga dapat mengubah nilai primitif seperti string, angka, boolean, dan `null`.

**Code Snippet:**

```js
console.log(
  JSON.parse('"halo"'),
  JSON.parse("42"),
  JSON.parse("true"),
  JSON.parse("null")
);
```

**Output:**

```text
halo 42 true null
```

Setiap teks JSON berhasil diubah menjadi tipe nilai JavaScript yang sesuai.

### 4. Reviver untuk Mengubah Tipe Data

Fungsi `reviver` dapat digunakan untuk mengubah tipe data ketika proses parsing berlangsung.

**Code Snippet:**

```js
const data = JSON.parse(
  '{"umur":"25"}',
  (key, value) => {
    return key === "umur" ? Number(value) : value;
  }
);

console.log(data.umur, typeof data.umur);
```

**Output:**

```text
25 number
```

Nilai `umur` yang awalnya berupa string berhasil diubah menjadi tipe `number`.

### 5. Menangani JSON Tidak Valid dengan try...catch

Jika teks JSON tidak sesuai aturan sintaks, `JSON.parse()` akan menghasilkan `SyntaxError`. Kesalahan tersebut dapat ditangani menggunakan `try...catch`.

**Code Snippet:**

```js
try {
  JSON.parse("{nama:'Budi'}");
} catch (error) {
  console.log(error.name);
}
```

**Output:**

```text
SyntaxError
```

Kesalahan terjadi karena JSON menggunakan tanda kutip ganda untuk nama properti dan nilai string.

## Security and Privacy

1. **Validasi data eksternal:** Periksa data JSON yang berasal dari server atau pengguna sebelum digunakan dalam program.
2. **Gunakan try...catch:** Tangani kemungkinan `SyntaxError` ketika memproses JSON yang tidak valid.
3. **Hindari eval():** Gunakan `JSON.parse()` untuk membaca JSON. Jangan menggunakan `eval()` karena dapat mengeksekusi kode JavaScript.
4. **Jangan langsung mempercayai hasil parsing:** Data yang berhasil diparsing belum tentu memiliki struktur atau nilai yang sesuai dengan kebutuhan aplikasi.
5. **Lindungi informasi sensitif:** Hindari memasukkan kata sandi, token, atau informasi pribadi ke dalam data yang dapat diakses pihak yang tidak berwenang.
6. **Hindari parsing berulang:** Jangan memanggil `JSON.parse()` terhadap objek yang sudah dihasilkan dari proses parsing sebelumnya.
7. **Gunakan reviver dengan hati-hati:** Fungsi reviver dapat mengubah atau menghapus nilai sehingga penggunaannya harus disesuaikan dengan struktur data yang diharapkan.

## Technical Summary

`JSON.parse()` merupakan metode JavaScript untuk mengubah teks JSON menjadi nilai JavaScript. Metode ini mendukung objek, array, string, angka, boolean, dan `null`.

| Konsep | Keterangan |
|---|---|
| JSON.parse() | Mengubah teks JSON menjadi nilai JavaScript. |
| `text` | Parameter berisi teks JSON. |
| `reviver` | Fungsi untuk mengubah atau menghapus nilai selama parsing. |
| Object | Struktur data berupa pasangan properti dan nilai. |
| Array | Kumpulan nilai yang disusun berdasarkan indeks. |
| Primitive | Nilai seperti string, number, boolean, dan `null`. |
| SyntaxError | Kesalahan akibat sintaks JSON yang tidak valid. |
| try...catch | Menangani kesalahan proses parsing. |
| JSON.stringify() | Mengubah nilai JavaScript menjadi teks JSON. |

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Teknologi | JavaScript |
| Objek utama | `JSON` |
| Metode | `JSON.parse()` |
| Parameter pertama | `text` |
| Parameter kedua | `reviver` (opsional) |
| Jenis hasil | Object, Array, String, Number, Boolean, atau `null` |
| Penanganan kesalahan | `try...catch` |
| Standar | ECMAScript |
| Tujuan | Mengubah teks JSON menjadi nilai JavaScript. |

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |
| JavaScript ES5+ | Didukung |

## Reference
W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com
