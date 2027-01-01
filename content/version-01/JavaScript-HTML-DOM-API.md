---
date: 2026-12-29T01:50:00+07:00
title: "JavaScript HTML DOM API"
group: "JavaScript"
sorts: 60
terms: "programming"
owner: "Lulu Nafisha Lauda"
description: "A complete guide on the JavaScript HTML DOM API, explaining how to select, manipulate, create, and handle events on HTML elements dynamically."
---

## General

**HTML DOM API** (*Document Object Model Application Programming Interface*) merupakan antarmuka standar yang digunakan JavaScript untuk mengakses dan mengatur elemen maupun konten HTML. Melalui API ini, JavaScript dapat mengubah, menambahkan, atau menghapus bagian halaman web secara dinamis. Ketika halaman web dibuka, browser akan menyusun dokumen HTML menjadi struktur pohon objek yang disebut *DOM Tree*. Dengan struktur tersebut, setiap elemen HTML bisa diakses dan diatur menggunakan JavaScript.

## Attribute

Beberapa konsep dan fungsi utama yang tersedia dalam HTML DOM API antara lain:

1. **Seleksi Elemen (*Element Selection*)**  
   JavaScript memiliki beberapa metode untuk mencari dan mengambil elemen HTML, misalnya `getElementById()`, `querySelector()`, dan `querySelectorAll()`.

2. **Manipulasi Konten dan Gaya (*Content & Style Manipulation*)**  
   Properti seperti `textContent`, `innerHTML`, `style`, dan `classList` dapat digunakan untuk mengubah teks, susunan HTML, maupun tampilan CSS secara langsung. Perubahan ini dapat dilakukan tanpa harus memuat ulang halaman.

3. **Pengelolaan Event (*Event Handling*)**  
   Metode `addEventListener()` berfungsi untuk menangkap dan merespons tindakan pengguna, seperti mengeklik tombol, menekan tombol keyboard, atau menggerakkan mouse.

## Example

Berikut lima contoh penggunaan HTML DOM API dalam JavaScript beserta hasil yang ditampilkan:

### code snipet 1

Mengambil elemen HTML berdasarkan ID, lalu mengganti teks di dalamnya menggunakan `textContent`:

```javascript
// Asumsi HTML: <h1 id="company">Unknown</h1>
const heading = document.getElementById("company");
heading.textContent = "Daydream Inc.";
console.log(heading.textContent);
```

**Output:**
```text
Daydream Inc.
```

### code snipet 2

Menggunakan `querySelector()` untuk mengambil elemen pertama yang sesuai dengan selektor CSS:

```javascript
// Asumsi HTML: <p class="agent">Standby</p>
const agentText = document.querySelector(".agent");
agentText.textContent = "Agent Grapes aktif";
console.log(agentText.textContent);
```

**Output:**
```text
Agent Grapes aktif
```

### code snipet 3

Mengatur tampilan CSS suatu elemen secara langsung melalui properti `style`:

```javascript
// Asumsi HTML: <div id="alert-box">Status Normal</div>
const alertBox = document.getElementById("alert-box");
alertBox.style.color = "red";
alertBox.style.fontWeight = "bold";
console.log(alertBox.style.color);
```

**Output:**
```text
red
```

### code snipet 4

Membuat elemen HTML baru dengan `createElement()`, kemudian memasukkannya ke halaman menggunakan `appendChild()`:

```javascript
// Asumsi HTML: <ul id="squad-list"></ul>
const list = document.getElementById("squad-list");
const newItem = document.createElement("li");
newItem.textContent = "Hyunmoo Team 1";
list.appendChild(newItem);
console.log(list.children.length);
```

**Output:**
```text
1
```

### code snipet 5

Memasang *event listener* pada tombol dengan `addEventListener()` agar JavaScript dapat menjalankan fungsi ketika tombol diklik:

```javascript
// Asumsi HTML: <button id="report-btn">Kirim Laporan</button>
const button = document.getElementById("report-btn");
button.addEventListener("click", () => {
  console.log("Laporan dikirim ke Direktur Ho");
});
```

**Output:**
```text
(Saat tombol diklik): Laporan dikirim ke Direktur Ho
```

## Security and Privacy

Ketika menampilkan teks yang berasal dari input pengguna ke halaman web melalui DOM API, sebaiknya gunakan **`textContent`** daripada `innerHTML`. Jika `innerHTML` digunakan untuk memasukkan data yang belum disanitasi, hal tersebut dapat menimbulkan celah keamanan *Cross-Site Scripting* (XSS). Celah ini memungkinkan penyerang menyisipkan skrip berbahaya yang kemudian dijalankan di browser pengguna.

## Technical Summary

Browser mengubah dokumen HTML menjadi susunan bertingkat yang disebut *DOM Tree*. Dalam struktur tersebut, setiap tag HTML diwakili oleh *Element Node*, teks di dalam elemen menjadi *Text Node*, sedangkan atribut direpresentasikan sebagai *Attribute Node*. Untuk mengakses dan mengelola node-node tersebut secara langsung, HTML DOM API menyediakan objek global `document` sebagai titik awal.

## Spesifications

| Metode / Properti | Fungsi / Perilaku |
| :--- | :--- |
| `document.getElementById(id)` | Mengambil satu elemen berdasarkan atribut `id` |
| `document.querySelector(selector)` | Mengambil elemen pertama yang cocok dengan selektor CSS |
| `element.textContent` | Membaca atau mengubah isi teks murni dari elemen |
| `element.style` | Mengubah properti CSS *inline* pada elemen |
| `document.createElement(tag)` | Membuat elemen HTML baru di memori |
| `parent.appendChild(node)` | Menambahkan elemen anak baru ke dalam elemen induk |
| `element.addEventListener(event, fn)` | Menambahkan fungsi penangan saat event tertentu terjadi |

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `getElementById`, `createElement`, `appendChild` | Didukung | Didukung | Didukung | Didukung | Tidak (khusus Browser) |
| `querySelector`, `textContent`, `addEventListener` | Didukung | Didukung | Didukung | Didukung | Tidak (khusus Browser) |

## Reference

- W3Schools. (n.d.). *JavaScript HTML DOM*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_htmldom.asp
- MDN Web Docs. (n.d.). *Document Object Model (DOM)*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model
