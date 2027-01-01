---
date: 2026-12-29T09:44:00+07:00
title: The HTML DOM - Selecting Elements
group: JS HTML DOM
sorts: 61
terms: programing
owner: Salma Talitha Hidayat
description: Understanding the DOM tree and how to access HTML elements with JavaScript
---

## General

### Pohon DOM

Saat halaman web dimuat, peramban membuat representasi dokumen HTML yang menyerupai pohon. Setiap bagian dokumen menjadi simpul (*node*) di dalam pohon itu.

### Mengakses Elemen HTML

HTML DOM digunakan untuk mengakses elemen HTML. Cara yang paling umum adalah menggunakan `id` elemen tersebut.

## Attribute

| Atribut | Keterangan |
|---|---|
| `id="demo"` | Atribut HTML sebagai penanda elemen |
| `getElementById()` | Metode DOM untuk mencari elemen berdasarkan `id` |
| `innerHTML` | Properti DOM untuk mengambil atau mengubah konten |

## Example

### code snipet 1

Mengakses elemen berdasarkan `id`.

```html
<html>
<body>

<p id="demo"></p>

<script>
// Mengakses elemen paragraf
const myPara = document.getElementById("demo");

// Mengubah konten elemen tersebut
myPara.innerHTML = "Hello World!";
</script>

</body>
</html>
```

### code snipet 2

Mengakses elemen berdasarkan nama tag.

```javascript
const paragraphs = document.getElementsByTagName("p");
```

### code snipet 3

Mengakses elemen berdasarkan nama class.

```javascript
const items = document.getElementsByClassName("intro");
```

### code snipet 4

Mengambil elemen pertama yang cocok dengan selector CSS.

```javascript
const first = document.querySelector("p.intro");
```

### code snipet 5

Mengambil semua elemen yang cocok dengan selector CSS.

```javascript
const all = document.querySelectorAll("p.intro");
```

## Security and Privacy

Jangan memasukkan input pengguna langsung ke `innerHTML` karena berisiko XSS. Gunakan `textContent` untuk teks biasa.

## Technical Summary

DOM menyusun dokumen HTML sebagai pohon objek. JavaScript memilih elemen dengan metode pada objek `document`, lalu membaca atau mengubahnya.

## Spesifications

Materi ini mengikuti standar DOM yang diterapkan di peramban.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Chrome, Edge, Firefox, Safari, Opera | Didukung |
| HTML | DOM merepresentasikan dokumen HTML |

## Reference

- W3Schools. (n.d.-a). *JavaScript HTML DOM elements*. https://www.w3schools.com/js/js_htmldom_elements.asp
- W3Schools. (n.d.-b). *JavaScript HTML DOM methods*. https://www.w3schools.com/js/js_htmldom_methods.asp
