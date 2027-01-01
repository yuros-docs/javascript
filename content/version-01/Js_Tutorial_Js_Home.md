---
date: 2026-12-29T14:00:00+07:00
title: JavaScript Home
group: javascript
sorts: 51
terms: programing
owner: Ammadhita Aurelia Putri
description: Introduction to JavaScript as a web programming language, JavaScript functions, how to learn it through examples, and exercises provided by W3Schools.
---

## General

JavaScript merupakan bahasa pemrograman yang digunakan untuk mengatur perilaku halaman web. Dalam pengembangan web, terdapat tiga bahasa utama yang perlu dipelajari, yaitu HTML, CSS, dan JavaScript. HTML berfungsi untuk menentukan isi halaman web, CSS digunakan untuk mengatur tata letaknya, sedangkan JavaScript digunakan untuk membuat halaman web memiliki perilaku dan interaksi. JavaScript termasuk bahasa yang mudah dipelajari dan tutorial W3Schools menyediakan materi mulai dari dasar hingga perkembangan versi tahun 2026.

W3Schools menyediakan contoh kode pada setiap bagian pembelajaran melalui fitur *Try It Yourself*. Dengan fitur ini, pengguna dapat mengubah kode sumber dan melihat hasilnya secara langsung. Materi disusun berdasarkan urutan menu tutorial agar lebih mudah dipelajari. Pengguna juga dapat mengatur kecepatan belajarnya sendiri, mengulang materi yang belum dipahami, serta mengerjakan latihan dan kuis untuk menguji pengetahuan. JavaScript tidak perlu diunduh secara terpisah karena sudah tersedia pada browser di komputer, tablet, dan ponsel. Bahasa ini juga dapat digunakan secara gratis.

## Attribute

- **JavaScript:** Bahasa pemrograman untuk mengatur perilaku halaman web.
- **HTML:** Digunakan untuk menentukan isi halaman web.
- **CSS:** Digunakan untuk mengatur tata letak halaman web.
- **Try It Yourself:** Fitur untuk mengubah kode sumber dan melihat hasilnya secara langsung.
- **Source Code:** Kode program yang dapat diedit dan dicoba.
- **Tutorial:** Materi pembelajaran yang disusun berdasarkan urutan tertentu.
- **Examples:** Contoh kode untuk membantu memahami materi.
- **Learning Speed:** Kecepatan belajar yang dapat disesuaikan dengan kemampuan pengguna.
- **Practice Coding:** Kegiatan berlatih menulis kode untuk meningkatkan kemampuan pemrograman.
- **Exercises:** Latihan untuk menguji tingkat pemahaman pengguna.
- **Quiz:** Kuis untuk menguji kemampuan dalam memahami JavaScript.
- **Browser:** Aplikasi yang sudah mendukung penggunaan JavaScript.

## Example

### Code Snippet 1 – Menampilkan Tanggal dan Waktu

Contoh ini menggunakan JavaScript untuk menampilkan tanggal dan waktu ketika pengguna menekan tombol.

```html
<!DOCTYPE html>
<html>
<body>

<h2>My First JavaScript</h2>

<button onclick="document.getElementById('demo').innerHTML = Date()">
    Click me to display Date and Time
</button>

<p id="demo"></p>

</body>
</html>
```

**Output:**

Sebelum tombol diklik:

```text
My First JavaScript

[Click me to display Date and Time]
```

Setelah tombol diklik:

```text
My First JavaScript

[Click me to display Date and Time]

Mon Dec 28 2026 14:00:00 GMT+0700
```

*Catatan: Tanggal dan waktu akan mengikuti waktu saat tombol ditekan.*

### Code Snippet 2 – Mengubah Isi Halaman Web

Contoh ini menunjukkan bahwa JavaScript dapat mengubah teks yang ditampilkan pada halaman web melalui sebuah tombol.

```html
<!DOCTYPE html>
<html>
<body>

<h2>My First JavaScript</h2>

<p id="demo">Hello!</p>

<button onclick="document.getElementById('demo').innerHTML = 'Hello JavaScript!'">
    Click Me
</button>

</body>
</html>
```

**Output:**

Sebelum tombol diklik:

```text
My First JavaScript

Hello!

[Click Me]
```

Setelah tombol diklik:

```text
My First JavaScript

Hello JavaScript!

[Click Me]
```

### Code Snippet 3 – Mengubah Ukuran Tulisan

Contoh ini memperlihatkan penggunaan JavaScript untuk mengubah ukuran tulisan pada halaman web.

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo">Hello JavaScript!</p>

<button onclick="document.getElementById('demo').style.fontSize = '30px'">
    Change Text Size
</button>

</body>
</html>
```

**Output:**

Sebelum tombol diklik, tulisan tampil dengan ukuran normal. Setelah tombol diklik, tulisan berubah menjadi lebih besar.

### Code Snippet 4 – Menampilkan Pesan

Contoh ini menggunakan JavaScript untuk menampilkan pesan kepada pengguna ketika tombol ditekan.

```html
<!DOCTYPE html>
<html>
<body>

<h2>JavaScript Example</h2>

<button onclick="alert('Welcome to JavaScript!')">
    Click Me
</button>

</body>
</html>
```

**Output:**

Sebelum tombol diklik:

```text
JavaScript Example

[Click Me]
```

Setelah tombol diklik, browser menampilkan kotak pesan:

```text
Welcome to JavaScript!
```

### Code Snippet 5 – Mengubah Isi Paragraf

Contoh ini menunjukkan penggunaan JavaScript untuk mengganti isi paragraf melalui tombol. Kode memanfaatkan elemen HTML dan perintah JavaScript untuk memperbarui teks.

```html
<!DOCTYPE html>
<html>
<body>

<h2>JavaScript Example</h2>

<p id="demo">This is the original text.</p>

<button onclick="document.getElementById('demo').innerHTML = 'The text has changed!'">
    Change Text
</button>

</body>
</html>
```

**Output:**

Sebelum tombol diklik:

```text
JavaScript Example

This is the original text.

[Change Text]
```

Setelah tombol diklik:

```text
JavaScript Example

The text has changed!

[Change Text]
```

## Security and Privacy

Dalam menggunakan JavaScript, pengguna sebaiknya memastikan kode yang dijalankan berasal dari sumber tepercaya, menghindari penggunaan informasi pribadi yang tidak diperlukan, serta memeriksa kembali perubahan kode agar tidak menimbulkan kesalahan pada halaman web.

## Technical Summary

JavaScript adalah bahasa pemrograman yang digunakan untuk mengatur perilaku halaman web. Bahasa ini bekerja bersama HTML dan CSS dalam pengembangan web. W3Schools menyediakan tutorial, contoh kode interaktif, latihan, dan kuis untuk membantu pengguna mempelajari JavaScript. Pengguna dapat mencoba kode melalui fitur *Try It Yourself* serta mengatur kecepatan belajar sesuai kemampuan masing-masing.

## Spesifications

- **Programming Language:** JavaScript
- **Main Topic:** JavaScript Introduction
- **Main Functions:** Mengatur perilaku halaman web.
- **Related Languages:** HTML dan CSS.
- **Learning Feature:** Tutorial dan contoh kode.
- **Practice Feature:** Try It Yourself.
- **Additional Learning:** Exercises dan Quiz.
- **Availability:** Gratis digunakan.
- **Platform:** Browser pada komputer, tablet, dan ponsel.

## Compability

| Komponen | Keterangan |
|---|---|
| Computer | JavaScript dapat digunakan melalui browser pada komputer. |
| Tablet | JavaScript tersedia melalui browser pada tablet. |
| Smartphone | JavaScript tersedia melalui browser pada ponsel. |
| Try It Yourself | Digunakan untuk mencoba dan mengubah contoh kode secara langsung. |

## Reference

- W3Schools. (n.d.). *JavaScript tutorial*. https://www.w3schools.com/js/default.asp
