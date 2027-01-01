---
date: 2026-12-29 06:05:00 +0700
title: "JS Keyboard Events"
group: "JavaScript"
sorts: 66
terms: "programing"
owner: Ayu Kamila
description: "Understanding the use of keyboard events in JavaScript to detect when keyboard keys are pressed and released."
---

## General
Keyboard Events merupakan peristiwa dalam JavaScript yang terjadi ketika pengguna menekan atau melepaskan tombol pada keyboard. Melalui keyboard events, JavaScript dapat mendeteksi aktivitas keyboard dan menjalankan perintah tertentu berdasarkan tombol yang digunakan. Fitur ini dapat dimanfaatkan untuk membuat halaman web lebih interaktif, seperti mendeteksi tombol yang ditekan, mengatur pintasan keyboard, serta mengendalikan interaksi pengguna.

### Jenis-Jenis Keyboard Events
JavaScript memiliki beberapa jenis keyboard events yang digunakan untuk mendeteksi aktivitas pada keyboard, yaitu:
- **keydown:** Terjadi ketika tombol keyboard mulai ditekan.
- **keyup:** Terjadi ketika tombol keyboard dilepaskan.
- **keypress:** Terjadi ketika tombol karakter ditekan. Namun, event ini sudah tidak direkomendasikan (deprecated).
Event keypress hanya bekerja pada tombol karakter, seperti huruf dan angka, bukan tombol kontrol seperti Alt atau Backspace. Oleh karena itu, penggunaan keydown dan keyup lebih disarankan untuk mendeteksi aktivitas keyboard.

### The keydown Event
Event keydown digunakan untuk mendeteksi ketika pengguna menekan sebuah tombol pada keyboard. Event ini dapat dikombinasikan dengan addEventListener() agar elemen tertentu dapat merespons aktivitas keyboard.
Salah satu cara untuk mengetahui tombol yang ditekan adalah menggunakan properti event.key.

**Contoh penggunaan event.key:**
```
<input id="k" type="text" placeholder="Press a key">
<p id="demo"></p>

<script>
const k = document.getElementById("k");

k.addEventListener("keydown", function(event) {
  document.getElementById("demo").innerHTML =
    "You pressed: " + event.key;
});
</script>
```
**Output:**
Ketika pengguna mengetik huruf A, halaman akan menampilkan:
```
You pressed: a
```
Kode tersebut menggunakan addEventListener() untuk mendeteksi event keydown pada elemen input. Ketika tombol ditekan, nilai dari event.key akan ditampilkan pada elemen dengan ID demo.

### Key Properties
Objek KeyboardEvent menyediakan beberapa properti yang dapat digunakan untuk mengetahui tombol yang terlibat dalam suatu peristiwa keyboard. Dua properti utama yang dijelaskan adalah event.key dan event.code.
- **event.key**: Mengembalikan nilai atau karakter dari tombol yang ditekan. Nilainya dapat berubah sesuai pengaturan bahasa dan penggunaan tombol Shift.
- **event.code:** Mengembalikan kode fisik tombol keyboard. Nilainya tetap sama meskipun pengaturan bahasa keyboard berubah.
Sebagai contoh, ketika tombol Z ditekan, event.key dapat menghasilkan z atau Z jika tombol Shift digunakan. Sementara itu, event.code akan tetap menghasilkan KeyZ.

### Modifier Keys
JavaScript juga menyediakan properti untuk mendeteksi tombol tambahan atau modifier keys. Properti ini dapat digunakan untuk mengenali kombinasi tombol pada keyboard, misalnya kombinasi Ctrl + S.
Beberapa properti yang dapat digunakan adalah:
- **event.ctrlKey:** Mendeteksi apakah tombol Ctrl sedang ditekan.
- **event.shiftKey:** Mendeteksi apakah tombol Shift sedang ditekan.
- **event.altKey:** Mendeteksi apakah tombol Alt sedang ditekan.
- **event.metaKey:** Mendeteksi apakah tombol Meta sedang ditekan.
Properti tersebut membantu JavaScript mengenali kombinasi tombol sehingga dapat digunakan untuk membuat pintasan keyboard atau menjalankan perintah tertentu.

### Detect Enter
JavaScript dapat mendeteksi ketika pengguna menekan tombol Enter menggunakan event keydown dan properti event.code. Jika kode tombol yang terdeteksi adalah "Enter", program dapat menjalankan perintah tertentu.
**Contoh penggunaan event.code:**
 ```
 <input id="in01" type="text" placeholder="Press Enter">
<p id="demo"></p>

<script>
const in01 = document.getElementById("in01");

in01.addEventListener("keydown", function(event) {
  if (event.code === "Enter") {
    document.getElementById("demo").innerHTML =
      "Enter was pressed!";
  }
});
</script>
```
**Output:**
Ketika pengguna menekan tombol Enter pada input, halaman akan menampilkan:
```
Enter was pressed!
```
Kode tersebut memeriksa nilai event.code setiap kali tombol keyboard ditekan. Jika nilainya sama dengan "Enter", teks pemberitahuan akan ditampilkan pada halaman.

### Summary
Keyboard Events memungkinkan JavaScript mendeteksi dan menangani masukan dari keyboard. Fitur ini dapat digunakan untuk membuat berbagai interaksi pada halaman web, seperti validasi formulir, kontrol permainan, dan pintasan keyboard.

## Attribute
- **keydown:** Mendeteksi ketika tombol keyboard ditekan.
- **keyup:** Mendeteksi ketika tombol keyboard dilepaskan.
- **keypress:** Mendeteksi tombol karakter, tetapi sudah tidak direkomendasikan.
- **event.key:** Mengembalikan karakter atau nilai tombol yang ditekan.
- **event.code:** Mengembalikan kode tombol keyboard.
- **event.ctrlKey:** Mendeteksi tombol Ctrl.
- **event.shiftKey:** Mendeteksi tombol Shift.
- **event.altKey:** Mendeteksi tombol Alt.
- **event.metaKey:** Mendeteksi tombol Meta.
- **addEventListener():** Memasang event listener untuk mendeteksi aktivitas keyboard.

## Example
###  code snipet 1: Mendeteksi Tombol yang Ditekan
```
<input id="key1" type="text" placeholder="Press a key">
<p id="result1"></p>

<script>
document.getElementById("key1").addEventListener("keydown", function(event) {
  document.getElementById("result1").innerHTML =
    "You pressed: " + event.key;
});
</script>
```
**Output:**
```
You pressed: a
```
**Penjelasan:** Program mendeteksi tombol yang ditekan menggunakan keydown. Properti event.key mengambil karakter tombol tersebut dan menampilkannya pada halaman.

###  code snipet 2: Mendeteksi Tombol Enter
```
<input id="key2" type="text" placeholder="Press Enter">
<p id="result2"></p>

<script>
document.getElementById("key2").addEventListener("keydown", function(event) {
  if (event.code === "Enter") {
    document.getElementById("result2").innerHTML = "Enter was pressed!";
  }
});
</script>
```
**Output:**
```
Enter was pressed!
```
**Penjelasan:** Program memeriksa apakah tombol yang ditekan memiliki kode "Enter". Jika sesuai, pesan akan ditampilkan pada halaman.

###  code snipet 3: Menggunakan event.key
```
<input id="key3" type="text" placeholder="Press a key">
<p id="result3"></p>

<script>
document.getElementById("key3").addEventListener("keydown", function(event) {
  document.getElementById("result3").innerHTML = event.key;
});
</script>
```
**Output:**
```
b
```
**Penjelasan:** Ketika pengguna menekan tombol B, properti event.key mengembalikan karakter tombol tersebut untuk ditampilkan pada elemen paragraf.

###  code snipet 4: Menggunakan event.code
```
<input id="key4" type="text" placeholder="Press Z">
<p id="result4"></p>

<script>
document.getElementById("key4").addEventListener("keydown", function(event) {
  document.getElementById("result4").innerHTML = event.code;
});
</script>
```
**Output:**
```
KeyZ
```
**Penjelasan:** Properti event.code mengembalikan kode tombol yang ditekan. Ketika tombol Z digunakan, hasilnya adalah "KeyZ".

###  code snipet 5: Mendeteksi Kombinasi Tombol Ctrl
```
<input id="key5" type="text" placeholder="Press Ctrl">
<p id="result5"></p>

<script>
document.getElementById("key5").addEventListener("keydown", function(event) {
  if (event.ctrlKey) {
    document.getElementById("result5").innerHTML =
      "Ctrl key is pressed";
  }
});
</script>
```
**Output:**
```
Ctrl key is pressed
```
**Penjelasan:** Properti event.ctrlKey digunakan untuk mengetahui apakah tombol Ctrl sedang ditekan. Jika kondisi tersebut terpenuhi, halaman akan menampilkan pesan.

## Security and Privacy
Keyboard events dapat digunakan untuk membaca aktivitas tombol yang dilakukan pengguna pada elemen halaman. Oleh karena itu, penggunaannya perlu dibatasi sesuai kebutuhan halaman dan tidak digunakan untuk mengumpulkan informasi keyboard secara sembarangan.

## Technical Summary
Keyboard Events merupakan fitur JavaScript yang memungkinkan halaman web merespons aktivitas keyboard. Event yang umum digunakan adalah keydown dan keyup, sedangkan keypress sudah tidak direkomendasikan. Properti seperti event.key, event.code, dan modifier keys membantu program mengenali tombol yang ditekan.

## Spesifications
- **Bahasa pemrograman:** JavaScript.
- **Kategori:** HTML DOM Events.
- **Jenis event:** Keyboard Events.
- **Objek event:** KeyboardEvent.
- **Metode pendengar:** addEventListener().
- **Properti utama:** key, code, ctrlKey, shiftKey, altKey, dan metaKey.
  
## Compability
| Browser | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |

## Reference
- W3Schools. (n.d.). JavaScript Keyboard Events. https://www.w3schools.com/js/js_events_keyboard.asp
