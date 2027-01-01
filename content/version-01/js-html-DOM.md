---
date: 2026-12-29T09:00:00+07:00
title: "The HTML DOM"
group: "javascript"
sorts: 1
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for the HTML Document Object Model (DOM), covering the node tree structure, element selection via getElementById(), and content updates."
---

## General
HTML DOM (*HTML Document Object Model*) adalah model objek untuk dokumen HTML yang direpresentasikan peramban sebagai pohon simpul (*tree of nodes*) saat halaman dimuat. Setiap bagian dokumen—seperti `Document`, elemen HTML, atribut, dan teks—menjadi simpul di dalam pohon tersebut, dan JavaScript dapat mengakses serta mengubahnya, misalnya lewat `document.getElementById()`.

## Attribute

| Simpul / API | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `Document` | Node | Pemilik seluruh simpul di dalam dokumen HTML. |
| `<html>`, `<head>`, `<body>`, `<a>`, `<h1>` | Element Node | Simpul elemen struktur dan konten HTML. |
| `href` | Attribute Node | Simpul atribut yang melekat pada elemen (misalnya `<a>`). |
| `My Header` | Text Node | Simpul teks di dalam elemen HTML. |
| `document.getElementById()` | DOM Method | Mengambil elemen HTML berdasarkan nilai atribut `id`. |
| `innerHTML` | DOM Property | Mengatur atau membaca konten HTML di dalam elemen. |

## Example

### 1. Mengakses Paragraf dan Mengubah `innerHTML`
Mengambil elemen `#demo` lalu mengganti isinya menjadi `"Hello World!"`.

```html
<html>
<body>

<p id="demo"></p>

<script>
const myPara = document.getElementById("demo");
myPara.innerHTML = "Hello World!";
</script>

</body>
</html>
```

### 2. Memperbarui Konten dengan `textContent`
Menulis teks polos tanpa mem-parsing tag HTML di dalamnya.

```javascript
const heading = document.getElementById("title");
heading.textContent = "Struktur Pohon DOM";
```

### 3. Membaca Atribut Elemen dari Pohon DOM
Mengakses nilai atribut seperti `href` pada tautan.

```javascript
const link = document.getElementById("docs-link");
const targetUrl = link.getAttribute("href");
console.log(targetUrl);
```

### 4. Memeriksa Keberadaan Elemen Sebelum Manipulasi
Menghindari `TypeError` jika elemen target belum tersedia saat skrip berjalan.

```javascript
const target = document.getElementById("status");
if (target) {
  target.textContent = "DOM siap digunakan";
}
```

### 5. Membuat dan Menambahkan Simpul Elemen Baru
Menambah simpul anak ke dalam `<body>` secara terprogram.

```javascript
const note = document.createElement("p");
note.textContent = "Simpul baru ditambahkan ke DOM.";
document.body.appendChild(note);
```

## Security and Privacy
Hindari mengisi `innerHTML` dengan data mentah dari pengguna karena berisiko memicu XSS; gunakan `textContent` atau `createElement()` untuk konten dinamis, serta pastikan tidak ada informasi sensitif yang disuntikkan ke atribut DOM.

## Technical Summary
Peramban mem-parsing HTML menjadi struktur `Node` hierarkis di memori; pemanggilan `document.getElementById()` melakukan pencarian berbasis indeks ID untuk mengembalikan referensi `Element` (atau `null`).

## Spesifications
WHATWG DOM Living Standard (`Document`, `Node`, `Element`, `Attr`, `Text`, `Document.getElementById`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Implementasi DOM standar penuh. |
| Firefox / Safari | Didukung penuh | Perilaku pohon simpul dan `getElementById()` konsisten. |
| Node.js / Non-DOM | Tidak tersedia | Memerlukan lingkungan peramban atau *polyfill* DOM. |

## Reference
- W3Schools. (n.d.). *JavaScript HTML DOM*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_htmldom.asp
- MDN Web Docs. (n.d.). *Document Object Model (DOM)*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model
