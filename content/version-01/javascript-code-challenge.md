---
date: 2026-12-28T20:04:00+07:00
title: "Tantangan Kode JSON JavaScript (JavaScript JSON Code Challenge)"
group: "JavaScript"
sorts: 2
terms: "javascript, json, json parse, json stringify, object, array, serialization, deserialization"
owner: "Maulana Malik Ibrahim"
description: "Learning JSON manipulation in JavaScript using JSON.parse() and JSON.stringify(), including converting object data, accessing arrays, adding properties, and creating object copies."
---

# Tantangan Kode JSON JavaScript (*JavaScript JSON Code Challenge*)

JSON (*JavaScript Object Notation*) adalah format pertukaran data yang digunakan untuk menyimpan dan mengirimkan informasi. JSON memiliki bentuk teks yang mudah dibaca dan digunakan oleh berbagai bahasa pemrograman.

JavaScript menyediakan dua metode utama untuk mengolah JSON, yaitu `JSON.parse()` dan `JSON.stringify()`. Metode `JSON.parse()` digunakan untuk mengubah teks JSON menjadi objek JavaScript, sedangkan `JSON.stringify()` digunakan untuk mengubah objek JavaScript menjadi teks JSON.

Tantangan ini melatih penggunaan kedua metode tersebut dengan mengolah data seseorang bernama John, mengubah umurnya menjadi 31 tahun, menampilkan informasi mobil, dan mencetak kembali objek dalam format JSON.

## General

### 1. Pengertian JSON

JSON (*JavaScript Object Notation*) merupakan format teks yang digunakan untuk menyimpan dan bertukar data.

JSON memiliki struktur yang mirip dengan objek JavaScript, tetapi JSON merupakan format teks dengan aturan penulisan tersendiri.

Contoh JSON:

```json
{
  "name": "John",
  "age": 30,
  "cars": ["Ford", "BMW", "Fiat"]
}
```

Data tersebut memiliki tiga properti:
- `name`: menyimpan nama seseorang.
- `age`: menyimpan umur seseorang.
- `cars`: menyimpan daftar mobil dalam bentuk array.

### 2. Mengubah JSON Menjadi Objek dengan `JSON.parse()`

`JSON.parse()` merupakan metode JavaScript yang digunakan untuk mengubah teks JSON menjadi nilai JavaScript.

Contoh:

```js
const text = '{"name":"John","age":30}';

const person = JSON.parse(text);

console.log(person.name);
console.log(person.age);
```

**Output:**

```text
John
30
```

Setelah diproses menggunakan `JSON.parse()`, data JSON dapat diakses seperti objek JavaScript biasa.

### 3. Mengubah Objek Menjadi JSON dengan `JSON.stringify()`

`JSON.stringify()` digunakan untuk mengubah objek atau nilai JavaScript menjadi teks JSON.

Contoh:

```js
const person = {
  name: "John",
  age: 31
};

const jsonText = JSON.stringify(person);

console.log(jsonText);
```

**Output:**

```text
{"name":"John","age":31}
```

Hasil dari `JSON.stringify()` berupa string yang mengikuti format JSON.

### 4. Mengakses dan Mengubah Properti Objek

Setelah teks JSON diubah menjadi objek JavaScript, setiap properti dapat diakses dan diubah menggunakan notasi titik.

Contoh:

```js
const person = {
  name: "John",
  age: 30
};

person.age = 31;

console.log(person.age);
```

**Output:**

```text
31
```

Properti `age` yang awalnya bernilai `30` berhasil diubah menjadi `31`.

### 5. Mengakses Data Array dalam JSON

JSON mendukung struktur array untuk menyimpan beberapa nilai dalam satu properti.

Contoh:

```js
const person = {
  name: "John",
  cars: ["Ford", "BMW", "Fiat"]
};

console.log(person.cars[0]);
console.log(person.cars.length);
```

**Output:**

```text
Ford
3
```

Indeks array dimulai dari `0`, sehingga `cars[0]` mengakses mobil pertama. Properti `length` digunakan untuk mengetahui jumlah elemen dalam array.

### 6. Menampilkan JSON dengan Pretty Print

`JSON.stringify()` memiliki parameter tambahan yang dapat digunakan untuk mengatur tampilan hasil JSON agar lebih mudah dibaca.

Sintaks:

```js
JSON.stringify(value, replacer, space);
```

Keterangan:
- `value`: objek atau nilai JavaScript yang akan diubah menjadi JSON.
- `replacer`: fungsi atau array yang menentukan properti yang akan disertakan.
- `space`: menentukan jumlah spasi atau karakter untuk indentasi.

Contoh:

```js
const person = {
  name: "John",
  age: 31
};

console.log(JSON.stringify(person, null, 2));
```

**Output:**

```json
{
  "name": "John",
  "age": 31
}
```

Angka `2` digunakan untuk memberikan indentasi sebanyak dua spasi pada setiap tingkat struktur JSON.

## Attributes

| Metode / Properti | Fungsi |
|---|---|
| `JSON.parse()` | Mengubah teks JSON menjadi nilai JavaScript. |
| `JSON.stringify()` | Mengubah nilai JavaScript menjadi teks JSON. |
| `person.name` | Mengakses properti `name` pada objek. |
| `person.age` | Mengakses atau mengubah properti `age`. |
| `person.cars` | Mengakses array mobil pada objek. |
| `cars[index]` | Mengakses elemen array berdasarkan indeks. |
| `cars.length` | Mengetahui jumlah elemen dalam array. |
| `JSON.stringify(value, replacer, space)` | Mengubah nilai JavaScript menjadi JSON dengan pengaturan tambahan. |

## Example

### 1. Solusi Inti Tantangan

Teks JSON diubah menjadi objek menggunakan `JSON.parse()`. Setelah itu, umur John diubah menjadi 31, informasi mobil ditampilkan, dan objek diubah kembali menjadi teks JSON menggunakan `JSON.stringify()`.

**Code Snippet:**

```js
const text = '{"name":"John","age":30,"cars":["Ford","BMW","Fiat"]}';

const person = JSON.parse(text);

person.age = 31;

console.log(`${person.name} drives a ${person.cars[0]}`);

console.log(JSON.stringify(person));
```

**Output:**

```text
John drives a Ford
{"name":"John","age":31,"cars":["Ford","BMW","Fiat"]}
```

### 2. Pretty Print dengan `JSON.stringify()`

Parameter ketiga pada `JSON.stringify()` dapat digunakan untuk mengatur indentasi agar hasil JSON lebih mudah dibaca.

**Code Snippet:**

```js
const obj = {
  name: "John",
  age: 31
};

console.log(JSON.stringify(obj, null, 2));
```

**Output:**

```json
{
  "name": "John",
  "age": 31
}
```

### 3. Mengakses Mobil Kedua dan Jumlah Mobil

Array dalam objek JSON dapat diakses menggunakan indeks. Properti `length` digunakan untuk mengetahui jumlah elemen di dalam array.

**Code Snippet:**

```js
const person = JSON.parse(
  '{"name":"John","cars":["Ford","BMW","Fiat"]}'
);

console.log(person.cars[1], person.cars.length);
```

**Output:**

```text
BMW 3
```

`person.cars[1]` menghasilkan `"BMW"` karena indeks array dimulai dari `0`, sedangkan `person.cars.length` menghasilkan `3` karena terdapat tiga mobil.

### 4. Menambahkan Properti Baru Sebelum Stringify

Objek JavaScript dapat ditambahkan properti baru sebelum diubah kembali menjadi teks JSON.

**Code Snippet:**

```js
const person = JSON.parse(
  '{"name":"John","age":31}'
);

person.city = "Jakarta";

console.log(JSON.stringify(person));
```

**Output:**

```text
{"name":"John","age":31,"city":"Jakarta"}
```

Properti `city` berhasil ditambahkan ke dalam objek dan ikut disertakan ketika objek diubah menjadi teks JSON.

### 5. Menyalin Objek dengan Parse dan Stringify

Kombinasi `JSON.stringify()` dan `JSON.parse()` dapat digunakan untuk membuat salinan objek sederhana.

**Code Snippet:**

```js
const a = {
  name: "John",
  age: 30
};

const b = JSON.parse(JSON.stringify(a));

b.age = 31;

console.log(a.age, b.age);
```

**Output:**

```text
30 31
```

Objek `b` merupakan salinan terpisah dari objek `a` untuk data sederhana tersebut. Perubahan pada `b.age` tidak mengubah `a.age`.

**Catatan:** Teknik ini hanya cocok untuk data yang dapat direpresentasikan dengan JSON. Nilai seperti `undefined`, fungsi, `Symbol`, serta objek khusus tertentu tidak dapat disalin secara utuh menggunakan metode ini.

## Security and Privacy

1. **Validasi data JSON:** Gunakan `try...catch` ketika memproses JSON dari sumber eksternal karena teks JSON yang tidak valid dapat menghasilkan `SyntaxError`.
2. **Jangan langsung mempercayai data:** Data JSON dari pengguna atau server perlu diperiksa sebelum digunakan oleh program.
3. **Hindari penggunaan `eval()`:** Gunakan `JSON.parse()` untuk membaca JSON. Jangan menggunakan `eval()` untuk memproses teks JSON karena dapat mengeksekusi kode JavaScript.
4. **Lindungi informasi pribadi:** Jangan memasukkan kata sandi, token, atau informasi sensitif ke dalam JSON yang dapat diakses secara tidak semestinya.
5. **Perhatikan penggunaan `innerHTML`:** Jika data JSON ditampilkan pada halaman HTML, gunakan `textContent` untuk menampilkan teks biasa agar mengurangi risiko Cross-Site Scripting (XSS).
6. **Perhatikan batasan penyalinan:** `JSON.stringify()` dan `JSON.parse()` tidak mempertahankan seluruh jenis nilai maupun struktur objek JavaScript.

## Technical Summary

JSON merupakan format teks untuk menyimpan dan bertukar data. JavaScript menyediakan `JSON.parse()` untuk mengubah JSON menjadi nilai JavaScript dan `JSON.stringify()` untuk mengubah nilai JavaScript menjadi teks JSON.

| Konsep | Keterangan |
|---|---|
| JSON | Format teks untuk menyimpan dan bertukar data. |
| `JSON.parse()` | Mengubah JSON menjadi nilai JavaScript. |
| `JSON.stringify()` | Mengubah nilai JavaScript menjadi JSON. |
| Object | Struktur data yang menyimpan pasangan properti dan nilai. |
| Array | Struktur data yang menyimpan kumpulan nilai berdasarkan indeks. |
| `person.age` | Mengakses atau mengubah umur seseorang. |
| `person.cars[0]` | Mengakses mobil pertama. |
| `person.cars.length` | Menghitung jumlah mobil. |
| Pretty Print | Menampilkan JSON dengan indentasi agar mudah dibaca. |
| `try...catch` | Menangani kesalahan ketika JSON tidak dapat diproses. |

## Specifications

| Spesifikasi | Keterangan |
|---|---|
| Teknologi | JavaScript |
| Format data | JSON |
| Metode utama | `JSON.parse()` dan `JSON.stringify()` |
| Struktur data | Object dan Array |
| Pengolahan properti | Mengakses, mengubah, dan menambahkan properti objek. |
| Pengolahan array | Mengakses elemen menggunakan indeks dan `length`. |
| Pretty Print | Menggunakan parameter `space` pada `JSON.stringify()`. |
| Tujuan | Mengolah dan mengubah data JSON dalam JavaScript. |

## Compatibility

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
