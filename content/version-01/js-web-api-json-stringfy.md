---
date: 2026-12-29T09:02:00+07:00
title: "The JSON.stringify() Method"
group: "javascript"
sorts: 2
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for the JavaScript JSON.stringify() method, covering serialization of objects and arrays, replacer and space parameters, and plain-text transport."
---

## General
Metode `JSON.stringify()` mengonversi nilai JavaScript menjadi teks berformat JSON (*string*) agar dapat dikirim ke server melalui HTTP, ditransmisikan antaraplikasi, atau disimpan ke berkas teks. Sintaksnya adalah `JSON.stringify(value, replacer, space)`, dengan `replacer` untuk memilih atau mengubah nilai serta `space` untuk mengatur indentasi keluaran.

## Attribute

| Parameter / Anggota | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `value` | Any | Nilai JavaScript yang akan dikonversi menjadi teks JSON. |
| `replacer` | Function / Array (opsional) | Memilih atau mentransformasi nilai/properti saat serialisasi. |
| `space` | Number / String (opsional) | Mengatur indentasi atau spasi pemformatan teks JSON. |
| `JSON.stringify()` | Method | Mengembalikan representasi *string* JSON dari nilai input. |

## Example

### 1. Mengonversi Object ke JSON Text
Menyerialisasi objek `person` menjadi *string* JSON.

```javascript
const person = {
  name: "John",
  age: 30,
  city: "New York"
};

const text = JSON.stringify(person);
console.log(text); // {"name":"John","age":30,"city":"New York"}
```

### 2. Mengonversi Array ke JSON Text
Menyerialisasi array `cars` menjadi *string* JSON.

```javascript
const cars = ["Ford", "Volvo", "BMW"];
const text = JSON.stringify(cars);
console.log(text); // ["Ford","Volvo","BMW"]
```

### 3. Menyaring Properti dengan Array `replacer`
Membatasi *field* yang ikut terserialisasi ke teks JSON.

```javascript
const person = {
  name: "John",
  age: 30,
  city: "New York"
};

const text = JSON.stringify(person, ["name", "city"]);
console.log(text); // {"name":"John","city":"New York"}
```

### 4. Menggunakan Fungsi `replacer`
Mengubah nilai tertentu selama proses konversi berlangsung.

```javascript
const person = {
  name: "John",
  age: 30,
  city: "New York"
};

const text = JSON.stringify(person, (key, value) =>
  key === "age" ? value + 1 : value
);
console.log(text); // {"name":"John","age":31,"city":"New York"}
```

### 5. Memformat Output dengan `space`
Menambahkan indentasi agar JSON mudah dibaca saat disimpan atau diperiksa.

```javascript
const person = {
  name: "John",
  age: 30,
  city: "New York"
};

const text = JSON.stringify(person, null, 2);
console.log(text);
```

## Security and Privacy
Pastikan nilai atau objek yang di-`stringify` tidak memuat kredensial, token, atau data pribadi sensitif sebelum dikirim lewat HTTP atau disimpan ke berkas teks; saring *field* terlebih dahulu sebelum serialisasi.

## Technical Summary
`JSON.stringify()` menelusuri properti *enumerable* milik objek secara rekursif, menerapkan `replacer` jika ada, lalu menyusun *string* JSON dengan indentasi sesuai `space`.

## Spesifications
ECMAScript Specification (`JSON.stringify ( value [ , replacer [ , space ] ] )`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Implementasi ECMAScript standar. |
| Firefox / Safari | Didukung penuh | Perilaku serialisasi dan parameter konsisten. |
| Node.js / Deno | Didukung penuh | Tersedia secara bawaan di runtime server. |

## Reference
- W3Schools. (n.d.). *JavaScript JSON Stringify*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_json_stringify.asp
- MDN Web Docs. (n.d.). *JSON.stringify()*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify
