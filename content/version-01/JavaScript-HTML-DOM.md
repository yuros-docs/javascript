---
date: 2026-12-28T00:17:00+07:00
title: "HTML DOM Document Properties and Methods"
group: "JavaScript"
sorts: 55
terms: "programing"
owner: Aisha Kamila
description: "Comprehensive reference documentation on the properties and methods of the HTML DOM Document object in JavaScript (revised January 2026) for manipulating elements, events, and metadata on web pages."
---

## General
Objek **HTML DOM Document** merupakan representasi akar (*root*) dari sebuah dokumen HTML yang dimuat di dalam browser web. Melalui objek `document`, JavaScript dapat mengakses, mencari, membuat, memodifikasi, hingga menghapus elemen HTML, mengatur *event listener*, membaca informasi metadata (seperti `title`, `URL`, `cookie`, dan `readyState`), serta berinteraksi dengan struktur pohon DOM (*Document Object Model*) secara dinamis[cite: 18].

## Attribute
Berikut adalah daftar properti dan metode utama pada objek `document` (revisi Januari 2026):

- **Seleksi & Pencarian Elemen**
  - `getElementById()`: Mengembalikan elemen yang memiliki atribut `id` sesuai nilai yang ditentukan.
  - `getElementsByClassName()`: Mengembalikan `HTMLCollection` berisi seluruh elemen dengan nama kelas tertentu.
  - `getElementsByName()`: Mengembalikan *live* `NodeList` berisi seluruh elemen dengan atribut `name` tertentu.
  - `getElementsByTagName()`: Mengembalikan `HTMLCollection` berisi seluruh elemen dengan nama tag tertentu.
  - `querySelector()`: Mengembalikan elemen pertama yang cocok dengan *CSS selector* yang ditentukan.
  - `querySelectorAll()`: Mengembalikan *static* `NodeList` berisi seluruh elemen yang cocok dengan *CSS selector* yang ditentukan.
- **Pembuatan & Manipulasi Node**
  - `createElement()`, `createTextNode()`, `createAttribute()`, `createComment()`, `createDocumentFragment()`: Membuat node elemen, teks, atribut, komentar, atau fragmen dokumen kosong.
  - `adoptNode()` & `importNode()`: Mengadopsi atau mengimpor node dari dokumen lain.
  - `normalize()`: Menghapus node teks kosong dan menggabungkan node yang berdekatan.
- **Event & Interaksi**
  - `addEventListener()` & `removeEventListener()`: Menambahkan atau menghapus *event handler* pada dokumen.
  - `createEvent()`: Membuat objek *event* baru.
  - `activeElement`: Mengembalikan elemen yang sedang aktif/fokus di dalam dokumen.
  - `hasFocus()`: Mengembalikan nilai boolean yang menunjukkan apakah dokumen sedang memiliki fokus.
  - `designMode`: Mengontrol apakah seluruh dokumen dapat diedit secara langsung oleh pengguna atau tidak.
- **Koleksi & Struktur Dokumen**
  - `body`, `head`, `documentElement`, `doctype`: Mengakses elemen `<body>`, `<head>`, `<html>`, serta deklarasi DOCTYPE dokumen.
  - `forms`, `images`, `links`, `scripts`, `embeds`: Mengembalikan koleksi elemen `<form>`, `<img>`, `<a>`/`<area>`, `<script>`, dan `<embed>`.
- **Metadata, Aliran Output & Utilitas**
  - `title`, `URL`, `documentURI`, `baseURI`, `domain`, `referrer`, `lastModified`, `characterSet`, `readyState`, `cookie`, `defaultView`, `implementation`.
  - `open()`, `close()`, `write()`, `writeln()`: Membuka, menutup, serta menulis ekspresi HTML atau kode JavaScript ke aliran output dokumen.
- **Properti/Metode Usang (*Deprecated*)**
  - `anchors`, `applets`, `charset`, `documentMode`, `domConfig`, `execCommand()`, `inputEncoding`, `normalizeDocument()`, `renameNode()`, `strictErrorChecking`[cite: 18].

## Example

### code snipet 1
**Memilih Elemen dengan `querySelector()` dan `querySelectorAll()`**
```javascript
const heading = document.querySelector("h1");
heading.style.color = "navy";

const cards = document.querySelectorAll(".card-item");
cards.forEach((card) => {
  card.style.border = "1px solid #ccc";
});
```

### code snipet 2
**Membuat dan Menambahkan Elemen Baru Menggunakan `createDocumentFragment()` dan `createElement()`**
```javascript
const fragment = document.createDocumentFragment();
const items = ["Beranda", "Dokumentasi", "Tentang"];

items.forEach((label) => {
  const li = document.createElement("li");
  const text = document.createTextNode(label);
  li.appendChild(text);
  fragment.appendChild(li);
});

document.getElementById("navList").appendChild(fragment);
```

### code snipet 3
**Mengelola *Event Listener* Global pada Dokumen (`addEventListener()` & `removeEventListener()`)**
```javascript
function handleKeyPress(event) {
  if (event.key === "Escape") {
    console.log("Tombol Escape ditekan!");
  }
}

document.addEventListener("keydown", handleKeyPress);

// Untuk menghapus event listener saat tidak lagi diperlukan:
// document.removeEventListener("keydown", handleKeyPress);
```

### code snipet 4
**Membaca Status dan Metadata Dokumen (`readyState`, `title`, `URL`, `lastModified`)**
```javascript
document.addEventListener("readystatechange", () => {
  if (document.readyState === "complete") {
    console.log("Judul:", document.title);
    console.log("URL:", document.URL);
    console.log("Terakhir Diubah:", document.lastModified);
  }
});
```

### code snipet 5
**Mengakses Koleksi Formulir (`forms`) dan Elemen Fokus (`activeElement`)**
```javascript
const totalForms = document.forms.length;
console.log("Jumlah formulir di halaman:", totalForms);

document.addEventListener("focusin", () => {
  const focused = document.activeElement;
  console.log("Elemen yang sedang fokus:", focused.tagName);
});
```

## Security and Privacy
- **Hindari `document.write()` dan `writeln()`**: Penggunaan `write()` atau `writeln()` pada dokumen yang sudah selesai dimuat dapat menimpa seluruh halaman dan berisiko membuka celah *Cross-Site Scripting* (XSS) apabila menerima input pengguna yang tidak disanitasi[cite: 18].
- **Keamanan `document.cookie`**: Cookie yang dapat dibaca langsung melalui JavaScript rentan dicuri jika terjadi serangan XSS. Untuk token autentikasi atau data sensitif, selalu terapkan atribut `HttpOnly`, `Secure`, dan `SameSite` dari sisi server[cite: 18].
- **Hindari Fitur *Deprecated***: Jangan menggunakan properti dan metode yang telah ditandai *deprecated* seperti `execCommand()`, `documentMode`, atau `domConfig` karena sudah tidak mendapat dukungan pembaruan keamanan pada standar web modern[cite: 18].

## Technical Summary
Objek `document` merupakan antarmuka utama dari spesifikasi *Document Object Model* (DOM) yang diakses melalui `window.document` (atau `document.defaultView` untuk arah sebaliknya)[cite: 18]. Metode pencarian klasik seperti `getElementsByClassName()`, `getElementsByTagName()`, dan `getElementsByName()` mengembalikan koleksi bersifat *live* (`HTMLCollection` atau *live* `NodeList`) yang otomatis diperbarui saat struktur DOM berubah, sedangkan `querySelectorAll()` mengembalikan *static* `NodeList`[cite: 18]. Untuk efisiensi rendering, penggunaan `createDocumentFragment()` memungkinkan pengembang menyusun banyak node di memori terlebih dahulu sebelum menyisipkannya sekali ke dalam DOM agar meminimalkan proses *reflow* dan *repaint* browser[cite: 18].

## Spesifications
- **Antarmuka**: `Document` / `HTMLDocument` (HTML DOM)
- **Bahasa Pemrograman**: JavaScript (ECMAScript)
- **Revisi Referensi**: Januari 2026
- **Kategori Koleksi Return**: `Element`, `HTMLCollection` (*live*), `NodeList` (*live* & *static*), `DocumentFragment`
- **Status Deprekasi**: 10 properti/metode ditandai *DEPRECATED* (`anchors`, `applets`, `charset`, `documentMode`, `domConfig`, `execCommand()`, `inputEncoding`, `normalizeDocument()`, `renameNode()`, `strictErrorChecking`)[cite: 18]

## Compability

| Teknologi / Lingkungan | Tingkat Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Browser Modern (Chrome, Edge, Firefox, Safari, Opera)** | Penuh (100%) | Mendukung seluruh properti dan metode aktif `document` sesuai standar web modern. |
| **HTML5 & CSS3** | Penuh (100%) | Terintegrasi penuh dengan selektor CSS pada `querySelector()` dan `querySelectorAll()`. |
| **Internet Explorer (Legacy)** | Parsial | Beberapa properti lama (`documentMode`, `anchors`, `applets`) hanya dipertahankan untuk kompatibilitas mundur dan kini sudah *deprecated*. |
| **Node.js (Server-side)** | Tidak Kompatibel (Bawaan) | Node.js tidak memiliki objek DOM `document` secara bawaan; memerlukan pustaka tambahan seperti `jsdom` untuk simulasi DOM. |

## Reference
- Mozilla Developer Network (MDN). (n.d.). *Document - Web APIs*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/Document
- W3Schools. (2026). *HTML DOM Document Object*. W3Schools Online Web Tutorials. https://www.w3schools.com/jsref/dom_obj_document.asp
