---
date: 2026-12-27T09:00:00+07:00
title: "Validasi API JavaScript"
group: "JavaScript"
sorts: 208
terms: "programming"
owner: Pasha Haikal Rabbaani
description: "Memvalidasi input menggunakan metode dan properti DOM Constraint Validation."
---

## General

### Metode DOM Validasi Batasan (Constraint Validation DOM Methods)

| Metode | Deskripsi |
| :--- | :--- |
| `checkValidity()` | Mengembalikan `true` jika elemen input berisi data yang valid. |
| `setCustomValidity()` | Mengatur properti `validationMessage` pada suatu elemen input. |

Jika kolom input mengandung data yang tidak valid (tidak sesuai), tampilkan sebuah pesan:

**Metode `checkValidity()`**
```html
<input id="id1" type="number" min="100" max="300" required>
<button onclick="myFunction()">OK</button>

<p id="demo"></p>

<script>
function myFunction() {
  const inpObj = document.getElementById("id1");
  if (!inpObj.checkValidity()) {
    document.getElementById("demo").innerHTML = inpObj.validationMessage;
  }
}
</script>
```


### Properti DOM Validasi Batasan (Constraint Validation DOM Properties)

| Properti | Deskripsi |
| :--- | :--- |
| `validity` | Berisi properti boolean yang berkaitan dengan validitas sebuah elemen input. |
| `validationMessage` | Berisi pesan yang akan ditampilkan oleh *browser* ketika validitas bernilai `false`. |
| `willValidate` | Menunjukkan apakah sebuah elemen input akan divalidasi atau tidak. |


### Properti Validitas (Validity Properties)

Properti `validity` pada suatu elemen input mengandung sejumlah properti yang berkaitan dengan validitas data:

| Properti | Deskripsi |
| :--- | :--- |
| `customError` | Diatur ke `true` jika pesan validitas kustom telah ditetapkan. |
| `patternMismatch` | Diatur ke `true` jika nilai elemen tidak cocok dengan atribut `pattern`-nya. |
| `rangeOverflow` | Diatur ke `true` jika nilai elemen lebih besar dari atribut `max`-nya. |
| `rangeUnderflow` | Diatur ke `true` jika nilai elemen lebih kecil dari atribut `min`-nya. |
| `stepMismatch` | Diatur ke `true` jika nilai elemen tidak valid berdasarkan atribut `step`-nya. |
| `tooLong` | Diatur ke `true` jika nilai elemen melebihi atribut `maxLength`-nya. |
| `typeMismatch` | Diatur ke `true` jika nilai elemen tidak valid berdasarkan atribut `type`-nya. |
| `valueMissing` | Diatur ke `true` jika elemen (dengan atribut `required`) tidak memiliki nilai. |
| `valid` | Diatur ke `true` jika nilai elemen valid. |


### Contoh

Jika angka dalam kolom input lebih besar dari 100 (atribut `max` input), tampilkan pesan:

**Properti `rangeOverflow`**
```html
<input id="id1" type="number" max="100">
<button onclick="myFunction()">OK</button>

<p id="demo"></p>

<script>
function myFunction() {
  let text = "Input OK";
  if (document.getElementById("id1").validity.rangeOverflow) {
    text = "Value too large";
  }
  document.getElementById("demo").innerHTML = text;
}
</script>
```

Jika angka dalam kolom input lebih kecil dari 100 (atribut `min` input), tampilkan pesan:

**Properti `rangeUnderflow`**
```html
<input id="id1" type="number" min="100">
<button onclick="myFunction()">OK</button>

<p id="demo"></p>

<script>
function myFunction() {
  let text = "Input OK";
  if (document.getElementById("id1").validity.rangeUnderflow) {
    text = "Value too small";
  }
  document.getElementById("demo").innerHTML = text;
}
</script>
```

Jika angka dalam kolom input tidak berada di antara 1 dan 10, atur pesan error kustom dan tampilkan:

**Metode `setCustomValidity()`**
```html
<input id="id1" type="number">
<button onclick="myFunction()">OK</button>

<p id="demo"></p>

<script>
function myFunction() {
  const input = document.getElementById("id1");
  const value = Number(input.value);
  let text = "Input OK";
  input.setCustomValidity("");
  if (input.value === "" || value < 1 || value > 10) {
    input.setCustomValidity("Please enter a number from 1 to 10");
  }
  if (!input.validity.valid) {
    text = input.validationMessage;
  }
  document.getElementById("demo").innerHTML = text;
}
</script>
```

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | JavaScript |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | API Web Storage |
| Materi lanjutan | API Web Worker |
| Tags | -- |

## Example

### Code Snippet 1: Memeriksa Input Kosong dengan `valueMissing`
```javascript
const inputNama = document.createElement("input");
inputNama.type = "text";
inputNama.required = true;
inputNama.value = "";

if (inputNama.validity.valueMissing) {
  console.log("Error: Kolom nama wajib diisi!");
} else {
  console.log("Input valid.");
}
```
**Output:**
```text
Error: Kolom nama wajib diisi!
```

### Code Snippet 2: Validasi Batas Angka dengan `rangeOverflow` & `rangeUnderflow`
```javascript
const inputUmur = document.createElement("input");
inputUmur.type = "number";
inputUmur.min = "18";
inputUmur.max = "60";
inputUmur.value = "15";

if (inputUmur.validity.rangeUnderflow) {
  console.log("Error: Umur minimal adalah 18 tahun.");
} else if (inputUmur.validity.rangeOverflow) {
  console.log("Error: Umur maksimal adalah 60 tahun.");
} else {
  console.log("Umur sesuai.");
}
```
**Output:**
```text
Error: Umur minimal adalah 18 tahun.
```

### Code Snippet 3: Validasi Format Email dengan `typeMismatch`
```javascript
const inputEmail = document.createElement("input");
inputEmail.type = "email";
inputEmail.value = "asta-bukan-email";

console.log("Valid?", inputEmail.checkValidity());
console.log("Type Mismatch?", inputEmail.validity.typeMismatch);
```
**Output:**
```text
Valid? false
Type Mismatch? true
```

### Code Snippet 4: Pesan Kesalahan Kustom dengan `setCustomValidity()`
```javascript
const inputKode = document.createElement("input");
inputKode.type = "text";
inputKode.value = "123";

if (inputKode.value.length < 5) {
  inputKode.setCustomValidity("Kode harus minimal 5 karakter.");
} else {
  inputKode.setCustomValidity("");
}

console.log("Valid?", inputKode.validity.valid);
console.log("Pesan:", inputKode.validationMessage);
```
**Output:**
```text
Valid? false
Pesan: Kode harus minimal 5 karakter.
```

### Code Snippet 5: Validasi Pola Regex dengan `patternMismatch`
```javascript
const inputPin = document.createElement("input");
inputPin.type = "text";
inputPin.pattern = "[0-9]{4}";
inputPin.value = "12ab";

if (inputPin.validity.patternMismatch) {
  console.log("PIN tidak valid! Harus tepat 4 digit angka.");
} else {
  console.log("PIN diterima.");
}
```
**Output:**
```text
PIN tidak valid! Harus tepat 4 digit angka.
```

## Security and Privacy

- **Keamanan:** validasi di sisi *browser* dapat dilewati pengguna, sehingga data tetap harus divalidasi ulang di server.

## Technical Summary

--

## Specifications

--

## Compatibility

--

## Reference

- W3Schools. (n.d.). *JavaScript validation API*. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_validation_api.asp
