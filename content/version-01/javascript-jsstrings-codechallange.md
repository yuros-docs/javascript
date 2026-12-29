---
date: 2026-12-29 08:19:00 +0700
title: JavaScript Strings Code Challenge
group: JS Strings
sorts: 159
terms: programing
owner: Salma Talitha Hidayat
description: The challenge of processing text using trim, toUpperCase, and indexOf
---

## General

### Tantangan: String

Tantangan ini menguji pemahaman metode string di JavaScript.

### Instruksi

Di dalam elemen `<script>`, selesaikan langkah berikut:

1. Gunakan `trim()` untuk menghapus spasi di awal dan akhir teks. Simpan hasilnya di variabel `clean`.
2. Gunakan `toUpperCase()` untuk mengubah teks `clean` menjadi huruf kapital. Simpan hasilnya di variabel `upper`.
3. Gunakan `indexOf()` untuk mencari kata `"fun"` di dalam `clean`. Simpan posisinya di variabel `pos`.
4. Tampilkan hasilnya di elemen dengan `id="demo"`.

### Hasil Output

```text
JAVASCRIPT IS FUN - position 14
```

## Attribute

| Atribut | Keterangan |
|---|---|
| `trim()` | Menghapus spasi di kedua ujung teks |
| `toUpperCase()` | Mengubah teks menjadi huruf kapital |
| `indexOf()` | Mencari posisi teks, dihitung mulai dari 0 |
| `innerHTML` | Mengisi konten elemen HTML |

## Example

### code snipet 1

Menghapus spasi.

```javascript
let text = "  JavaScript is fun  ";
let clean = text.trim(); // "JavaScript is fun"
```

### code snipet 2

Mengubah menjadi huruf kapital.

```javascript
let clean = "JavaScript is fun";
let upper = clean.toUpperCase(); // "JAVASCRIPT IS FUN"
```

### code snipet 3

Mencari posisi kata.

```javascript
let clean = "JavaScript is fun";
let pos = clean.indexOf("fun"); // 14
```

### code snipet 4

Menampilkan hasil dengan *template literal*.

```javascript
document.getElementById("demo").innerHTML = `${upper} - position ${pos}`;
```

### code snipet 5

Program lengkap.

```html
<!DOCTYPE html>
<html>
<body>

<h2>String Methods</h2>
<p id="demo"></p>

<script>
let text = "  JavaScript is fun  ";

// Step 1: remove the spaces at both ends
let clean = text.trim();

// Step 2: convert to upper case
let upper = clean.toUpperCase();

// Step 3: find the position of the word
let pos = clean.indexOf("fun");

// Step 4: show the result
document.getElementById("demo").innerHTML = `${upper} - position ${pos}`;
</script>

</body>
</html>
```

## Security and Privacy

Teks dalam contoh ini ditulis langsung di kode, jadi tidak berisiko. Jika teks berasal dari input pengguna, gunakan `textContent` sebagai pengganti `innerHTML` untuk mencegah serangan XSS.

## Technical Summary

Teks dibersihkan dengan `trim()`, diubah ke huruf kapital, lalu posisi kata `"fun"` dicari dengan `indexOf()`. Metode string tidak mengubah teks asli.

## Spesifications

Materi ini tidak memiliki spesifikasi teknis khusus.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Chrome, Edge, Firefox, Safari, Opera | Didukung |
| HTML5 | Kode dijalankan di dalam elemen `<script>` |

## Reference

- W3Schools. (n.d.). *JavaScript strings code challenge*. https://www.w3schools.com/js/js_challenges_strings.asp
