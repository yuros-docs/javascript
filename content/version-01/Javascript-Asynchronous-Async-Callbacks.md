---
date: 2026-12-29 06:23:00 +07:00
title: "JS Async Callbacks"
group: "JavaScript"
sorts: 224
terms: "programing"
owner: Ayu Kamila
description: "Understanding the use of callbacks in JavaScript to manage the order of function execution, whether synchronous or asynchronous."
---

## General
Asynchronous Callbacks merupakan konsep dalam JavaScript yang berkaitan dengan penggunaan fungsi callback untuk menjalankan fungsi lain setelah suatu proses selesai. Callback adalah fungsi yang diberikan sebagai argumen kepada fungsi lain. Fungsi penerima callback menentukan kapan fungsi tersebut akan dijalankan.
Callback dapat dijalankan secara langsung, beberapa saat kemudian, satu kali, atau berkali-kali. Callback sendiri tidak selalu bersifat asynchronous karena cara kerjanya bergantung pada fungsi yang memanggilnya. Dengan callback, sebuah fungsi dapat menentukan tindakan berikutnya tanpa harus menuliskan seluruh proses secara langsung di dalam fungsi tersebut.

### Why Use Callbacks? 
Callback digunakan untuk membuat fungsi menjadi lebih fleksibel. Daripada menentukan sendiri seluruh tindakan yang harus dilakukan berikutnya, sebuah fungsi dapat menerima callback dari pemanggilnya. Dengan begitu, pemanggil dapat menentukan fungsi apa yang akan dijalankan setelah proses tertentu.
**Contoh:**
```
function greet(name, callback) {
  callback("Hello " + name);
}

function display(message) {
  console.log(message);
}

greet("John", display);
```
**Output:**
```
Hello John
```
Pada contoh tersebut, fungsi display diberikan sebagai callback kepada fungsi greet. Fungsi greet kemudian menentukan kapan callback tersebut dijalankan dengan memberikan pesan sebagai argumen.

### Synchronous Callbacks
Synchronous callbacks adalah callback yang dijalankan secara langsung ketika fungsi penerimanya masih berjalan. Artinya, callback selesai dieksekusi sebelum fungsi utama mengembalikan hasilnya.
Tidak semua callback berkaitan dengan proses asynchronous. Callback dapat berjalan secara synchronous apabila fungsi yang menerimanya langsung memanggil callback tersebut.
**Contoh:**
```
function calculate(x, y, operation) {
  return operation(x, y);
}

function add(a, b) {
  return a + b;
}

let result = calculate(5, 3, add);

console.log(result);
```
**Output:**
```
8
```
Fungsi add digunakan sebagai callback pada fungsi calculate. Ketika calculate dijalankan, callback langsung dipanggil untuk menjumlahkan kedua angka. Karena prosesnya berlangsung langsung, contoh tersebut termasuk synchronous callback.

### Built-in Synchronous Callbacks
JavaScript memiliki beberapa metode bawaan yang menggunakan callback secara synchronous. Metode-metode tersebut menjalankan callback secara langsung selama proses metode berlangsung.
| Method | Cara Callback Dipanggil |
|---|---|
| forEach() | Satu kali untuk setiap elemen |
| map() | Satu kali untuk setiap elemen |
| filter() | Satu kali untuk setiap elemen |
| reduce() | Untuk setiap elemen |
| sort() | Untuk membandingkan nilai |

Metode tersebut tidak menjalankan callback secara asynchronous. Callback dipanggil langsung ketika metode sedang memproses data.

### Timing Problems
Masalah waktu dapat terjadi ketika program mencoba menggunakan hasil dari proses asynchronous sebelum proses tersebut selesai. Karena proses asynchronous membutuhkan waktu, nilai yang dihasilkan belum tentu tersedia ketika baris kode berikutnya dijalankan.
**Contoh:**
```
let result;

setTimeout(function() {
  result = 5;
}, 1000);

console.log(result);
```
**Output:**
```
undefined
```
Pada contoh tersebut, variabel result belum memiliki nilai ketika console.log() dijalankan. Hal ini terjadi karena fungsi di dalam setTimeout() baru dijalankan setelah jeda satu detik. Oleh karena itu, hasilnya masih undefined.

### The Callback Idea
Salah satu cara untuk menangani masalah waktu tersebut adalah menggunakan callback. Callback diberikan kepada fungsi asynchronous agar dapat dipanggil setelah hasil yang dibutuhkan tersedia.
Dengan cara ini, program tidak perlu mengambil hasil sebelum proses selesai. Sebaliknya, hasil akan diteruskan melalui callback ketika waktunya sudah tepat.

**Contoh:**
```
function done(value) {
  console.log(value);
}

setTimeout(function() {
  done(5);
}, 1000);
```
**Output setelah satu detik:**
```
5
```
Fungsi done() digunakan untuk menerima dan menampilkan nilai. Setelah satu detik, fungsi di dalam setTimeout() memanggil done(5). Dengan demikian, nilai baru digunakan setelah proses penundaan selesai.

### Asynchronous Callbacks
Asynchronous callbacks sering digunakan bersama API asynchronous. Dalam penggunaan ini, callback dijalankan setelah operasi asynchronous selesai. Namun, callback bukanlah bagian yang membuat proses menjadi asynchronous. API yang digunakanlah yang menentukan kapan callback akan dipanggil.
Salah satu contohnya adalah setTimeout(), yaitu fungsi yang menunda pemanggilan callback selama waktu tertentu.

**Contoh:**
```
function myDisplayer(message) {
  console.log(message);
}

setTimeout(function() {
  myDisplayer("Finished!");
}, 3000);
```

**Output setelah tiga detik:**
```
Finished!
```
Pada contoh tersebut, myDisplayer merupakan callback yang diberikan kepada setTimeout(). Angka 3000 menunjukkan waktu tunggu dalam milidetik sebelum callback dipanggil. Penundaan tersebut berasal dari setTimeout(), bukan dari fungsi callback.

Ketika memberikan fungsi sebagai argumen, fungsi ditulis tanpa tanda kurung agar tidak langsung dijalankan.
- Benar: setTimeout(myFunction, 3000)
- Salah: setTimeout(myFunction(), 3000)

### Event Handling
Callback juga sering digunakan dalam penanganan event JavaScript. Aktivitas pengguna seperti mengeklik tombol atau menekan keyboard dapat ditangani dengan memberikan fungsi callback kepada event listener.

Contoh:
```
document.getElementById("myButton")
  .addEventListener("click", displayDate);
```

Pada contoh tersebut, displayDate diberikan sebagai callback kepada addEventListener(). Fungsi tersebut akan dijalankan ketika pengguna mengeklik elemen yang memiliki ID myButton.

### Sequence Control
Sequence Control berkaitan dengan pengaturan urutan eksekusi beberapa fungsi. Misalnya, sebuah program perlu melakukan perhitungan terlebih dahulu, kemudian menampilkan hasilnya.

Salah satu cara adalah memanggil fungsi perhitungan dan fungsi penampil secara terpisah. Namun, cara tersebut mengharuskan kedua fungsi dipanggil secara langsung.

Callback dapat digunakan agar fungsi perhitungan menjalankan fungsi penampil setelah proses perhitungan selesai. Dengan demikian, fungsi yang menerima callback dapat mengatur kapan tindakan berikutnya dilakukan.

Contoh:
```
function myDisplayer(result) {
  console.log(result);
}

function myCalculator(num1, num2, myCallback) {
  let sum = num1 + num2;
  myCallback(sum);
}

myCalculator(5, 5, myDisplayer);
```

Output:
```
10
```

Pada contoh tersebut, myDisplayer diberikan sebagai callback kepada myCalculator. Setelah kedua angka dijumlahkan, hasilnya diteruskan ke fungsi callback untuk ditampilkan.

### Callback Chains
Callback Chains terjadi ketika sebuah callback menjalankan proses lain yang juga menggunakan callback. Jika proses tersebut terus berulang dan saling bersarang, kode dapat menjadi panjang dan sulit dibaca.
Kondisi ini dikenal sebagai callback hell atau pyramid of doom. Struktur kode yang terlalu banyak memiliki callback bersarang dapat menyulitkan proses pemahaman dan debugging.

Contoh:
```
step1(function(result1) {
  step2(result1, function(result2) {
    step3(result2, function(result3) {
      display(result3);
    });
  });
});
```

Pada contoh tersebut, setiap proses menunggu hasil dari proses sebelumnya. Karena callback ditulis secara bertingkat, alur program menjadi lebih sulit diikuti.
Promises dan async/await diperkenalkan untuk membantu membuat kode asynchronous lebih mudah dibaca dan dikelola.

### Summary
Callback merupakan fungsi yang diberikan sebagai argumen kepada fungsi lain. Callback dapat berjalan secara synchronous maupun asynchronous, bergantung pada fungsi atau API yang memanggilnya. Callback banyak digunakan untuk menangani hasil proses, mengatur urutan eksekusi, dan menangani event pengguna.

### Callback Alternatives
Penggunaan callback yang terlalu bersarang dapat membuat kode sulit ditulis, dibaca, dan diperbaiki. Oleh karena itu, JavaScript modern menyediakan alternatif berupa Promises dan sintaks async/await.
Keduanya membantu mengatur proses asynchronous dengan alur kode yang lebih mudah dipahami serta mendukung penanganan kesalahan yang lebih baik.

### When to Use a Callback?
Callback tetap menjadi konsep penting dalam JavaScript, terutama ketika sebuah fungsi perlu menunggu proses lain selesai sebelum menjalankan tindakan berikutnya. Contohnya adalah ketika program menunggu suatu file selesai dimuat sebelum melanjutkan proses.

## Attribute
- callback: Fungsi yang diberikan sebagai argumen kepada fungsi lain.
- setTimeout(): Menjalankan callback setelah waktu tunggu tertentu.
- addEventListener(): Memasang callback untuk menangani suatu event.
- forEach(): Menjalankan callback untuk setiap elemen array.
- map(): Menjalankan callback untuk setiap elemen dan menghasilkan array baru.
- filter(): Menjalankan callback untuk memilih elemen berdasarkan kondisi.
- reduce(): Menjalankan callback untuk mengolah elemen menjadi satu nilai.
- sort(): Menggunakan callback untuk membandingkan nilai.
- Promises: Alternatif untuk mengelola proses asynchronous.
- async/await: Sintaks untuk menulis proses asynchronous dengan alur yang lebih mudah dibaca.
  
## Example
###  code snipet 1: Membuat Callback Sederhana
```
function greet(name, callback) {
  callback("Hello " + name);
}

function display(message) {
  console.log(message);
}

greet("Ayu", display);
```
**Output:**
```
Hello Ayu
```
**Penjelasan:** Fungsi display diberikan sebagai callback kepada fungsi greet. Ketika greet dijalankan, callback dipanggil untuk menampilkan pesan sapaan.

###  code snipet 2: Menggunakan Synchronous Callback
```
function calculate(x, y, operation) {
  return operation(x, y);
}

function add(a, b) {
  return a + b;
}

let result = calculate(10, 5, add);

console.log(result);
```
**Output:**
```
15
```
**Penjelasan:** Fungsi add menjadi callback yang langsung dijalankan oleh calculate. Hasil penjumlahan kemudian dikembalikan dan ditampilkan.

###  code snipet 3: Menggunakan setTimeout()
```
function display(message) {
  console.log(message);
}

setTimeout(function() {
  display("Process completed");
}, 2000);
```
**Output setelah dua detik:**
```
Process completed
```
**Penjelasan:** Fungsi callback di dalam setTimeout() dijalankan setelah jeda dua detik. Setelah waktu tunggu selesai, fungsi display menampilkan pesan.


###  code snipet 4: Menggunakan Callback untuk Event
```
function showMessage() {
  console.log("Button clicked!");
}

document.getElementById("myButton")
  .addEventListener("click", showMessage);
```
**Output ketika tombol diklik:**
```
Button clicked!
```
**Penjelasan:** Fungsi showMessage digunakan sebagai callback pada addEventListener(). Fungsi tersebut akan dijalankan ketika pengguna mengeklik tombol dengan ID myButton.

###  code snipet 5: Mengatur Urutan Fungsi dengan Callback
```
function display(result) {
  console.log("Result: " + result);
}

function calculate(a, b, callback) {
  let sum = a + b;
  callback(sum);
}

calculate(7, 3, display);
```
**Output:**
```
Result: 10
```
**Penjelasan:** Fungsi calculate melakukan penjumlahan terlebih dahulu. Setelah hasil diperoleh, callback display dipanggil untuk menampilkan hasil perhitungan.

## Security and Privacy
Callback digunakan untuk mengatur jalannya fungsi dan menangani proses asynchronous. Penggunaannya perlu disusun dengan baik agar alur program mudah dipahami dan kesalahan dalam urutan eksekusi dapat dihindari. Pada proses yang melibatkan data pengguna, hasil yang diterima melalui callback juga perlu ditangani secara tepat.

## Technical Summary
Asynchronous Callbacks merupakan teknik JavaScript untuk menjalankan fungsi lain melalui callback. Callback dapat bersifat synchronous apabila langsung dipanggil oleh fungsi penerima, atau asynchronous apabila dipanggil setelah operasi tertentu selesai. Callback digunakan dalam setTimeout(), event handling, dan pengaturan urutan eksekusi fungsi. Penggunaan callback bersarang secara berlebihan dapat menyebabkan callback hell,

## Spesifications
- Bahasa pemrograman: JavaScript.
- Kategori: JavaScript Asynchronous.
- Konsep utama: Callback Functions.
- Jenis callback: Synchronous dan asynchronous.
- Penggunaan: Pengaturan urutan fungsi, event handling, dan operasi asynchronous.
- Metode terkait: setTimeout() dan addEventListener().
- Alternatif: Promises dan async/await.
  
## Compability
| Browser | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |

## Reference
- W3Schools. (n.d.). JavaScript Asynchronous Callbacks. https://www.w3schools.com/js/js_async_callbacks.asp
