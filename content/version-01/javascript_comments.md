---
date: 2026-12-27T23:16:00+07:00
title: Komentar pada JavaScript (JavaScript Comments)
group: JavaScript
sorts: 171
terms: programming, javascript, comments, single-line, multi-line
owner: Muhammad Syafiq Misy'al
description: A comprehensive guide on using single-line and multi-line comments in JavaScript for code documentation and testing.
---

## General

Dalam pemrograman JavaScript, **Comments (Komentar)** berfungsi sebagai catatan penjelasan yang disisipkan di dalam kode sumber agar lebih mudah dibaca dan dipahami oleh manusia. Seluruh teks yang ditandai sebagai komentar akan diabaikan sepenuhnya oleh mesin JavaScript (*JavaScript engine*) dan tidak akan pernah dieksekusi saat program berjalan.

Selain berperan sebagai dokumentasi alur logika program, komentar juga sangat berguna untuk menonaktifkan sementara baris kode tertentu (*prevent execution*). Teknik ini sering dimanfaatkan pengembang saat sedang melakukan proses *debugging* atau menguji alternatif kode tanpa perlu menghapus baris kode aslinya.

## Attribute

Berikut adalah jenis-jenis sintaks dan fungsi utama komentar pada bahasa pemrograman JavaScript:

* **Single-line Comments (`//`)**: Komentar satu baris yang diawali dengan dua garis miring (`//`). Seluruh teks setelah tanda `//` hingga akhir baris tersebut akan diabaikan oleh JavaScript. Jenis komentar ini paling umum digunakan untuk memberikan catatan singkat di atas atau di akhir baris kode.
* **Multi-line Comments (`/* ... */`)**: Komentar blok atau banyak baris yang diawali dengan `/*` dan diakhiri dengan `*/`. Seluruh teks di antara kedua tanda tersebut—meskipun mencakup banyak baris—akan diabaikan. Umumnya dipakai untuk dokumentasi formal yang panjang.
* **Prevent Execution (Penonaktifan Kode)**: Penggunaan tanda `//` di depan baris kode atau pembungkusan blok kode dengan `/* ... */` untuk mencegah baris tersebut dijalankan selama tahap pengujian (*testing*).

## Example

Berikut adalah 5 contoh implementasi komentar di JavaScript beserta output eksekusinya.

### Code Snippet 1: Single-Line Comment Sebelum Baris Kode

Menggunakan komentar satu baris (`//`) tepat di atas baris perintah untuk menjelaskan fungsi manipulasi elemen DOM.

```html
<!DOCTYPE html>
<html>
<body>

<h1 id="myH"></h1>
<p id="myP"></p>

<script>
// Mengubah isi heading:
document.getElementById("myH").innerHTML = "My First Page";

// Mengubah isi paragraf:
document.getElementById("myP").innerHTML = "My first paragraph.";
</script>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
My First Page

My first paragraph.
```

### Code Snippet 2: Single-Line Comment di Akhir Baris Kode (*Inline*)

Menempatkan komentar di sebelah kanan pernyataan kode untuk mendeskripsikan deklarasi dan operasi variabel secara ringkas.

```javascript
let x = 5;      // Mendeklarasikan x dan memberinya nilai 5
let y = x + 2;  // Mendeklarasikan y dan memberinya nilai x + 2

console.log("Nilai x:", x);
console.log("Nilai y:", y);
```

**Output (Konsol):**
```text
Nilai x: 5
Nilai y: 7
```

### Code Snippet 3: Multi-Line Comment (Komentar Blok)

Menggunakan pasangan tanda `/*` dan `*/` untuk menuliskan penjelasan detail yang terdiri dari beberapa baris sekaligus.

```html
<!DOCTYPE html>
<html>
<body>

<h1 id="myH"></h1>
<p id="myP"></p>

<script>
/*
Kode di bawah ini akan mengubah
elemen heading dengan id = "myH"
dan elemen paragraf dengan id = "myP"
di dalam halaman web saya:
*/
document.getElementById("myH").innerHTML = "My First Page";
document.getElementById("myP").innerHTML = "My first paragraph.";
</script>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
My First Page

My first paragraph.
```

### Code Snippet 4: Mencegah Eksekusi Satu Baris Kode dengan `//`

Menonaktifkan perintah perubahan heading menggunakan `//` agar hanya baris perubahan paragraf saja yang dieksekusi saat pengujian.

```html
<!DOCTYPE html>
<html>
<body>

<h1 id="myH">Heading Awal</h1>
<p id="myP">Paragraf Awal</p>

<script>
//document.getElementById("myH").innerHTML = "My First Page";
document.getElementById("myP").innerHTML = "My first paragraph.";
</script>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
Heading Awal

My first paragraph.
```

### Code Snippet 5: Mencegah Eksekusi Blok Kode dengan `/* ... */`

Membungkus beberapa baris perintah sekaligus menggunakan komentar blok agar tidak ada satu pun perintah di dalamnya yang dijalankan.

```javascript
let total = 100;

/*
total = total + 50;
total = total * 2;
console.log("Baris ini tidak akan pernah muncul");
*/

console.log("Total akhir:", total);
```

**Output (Konsol):**
```text
Total akhir: 100
```

## Security and Privacy

* **Kebocoran Informasi Sensitif (*Information Disclosure*)**: Karena JavaScript berjalan di sisi klien (*client-side*), siapa pun yang membuka *View Page Source* atau *Developer Tools* di browser dapat membaca seluruh komentar yang tidak dihapus. **Jangan pernah** menyimpan kata sandi (*password*), kunci API (*API keys*), token rahasia, atau catatan kerentanan sistem di dalam komentar JavaScript.
* **Pembersihan saat Produksi (*Minification*)**: Pada lingkungan produksi, disarankan menggunakan *build tools* atau *minifier* (seperti Terser atau Webpack) untuk menghapus seluruh komentar secara otomatis guna mengecilkan ukuran file sekaligus mencegah tereksposnya catatan internal pengembang ke publik.

## Technical Summary

* **Tokenisasi Lexer**: Pada tahap analisis leksikal (*lexing*), *parser* JavaScript mengenali karakter `//` sebagai penanda akhir token hingga karakter *newline* (`\n` atau `\r`), serta mengenali `/*` hingga `*/` sebagai satu blok *whitespace* yang diabaikan dalam pembuatan *Abstract Syntax Tree* (AST).
* **Tidak Mendukung Nested Block Comments**: JavaScript tidak mendukung komentar blok bersarang (`/* luar /* dalam */ */`). Tanda `*/` pertama yang ditemukan akan langsung menutup blok komentar, sehingga tanda `*/` kedua akan memicu *SyntaxError*.
* **Standar Dokumentasi (JSDoc)**: Komentar blok dengan format khusus `/** ... */` diakui secara luas oleh IDE modern sebagai standar dokumentasi **JSDoc** untuk memberikan informasi tipe parameter dan deskripsi fungsi secara otomatis.

## Specifications

| Komponen Teknis | Spesifikasi |
| :--- | :--- |
| **Bahasa Pemrograman** | JavaScript (ECMAScript / ES1 hingga versi terbaru) |
| **Sintaks Single-Line** | `// teks komentar` |
| **Sintaks Multi-Line** | `/* teks komentar */` |
| **Sintaks Dokumentasi** | `/** @param ... */` (Konvensi JSDoc) |
| **Dampak Performa Runtime** | Nol (Dihapus sepenuhnya pada fase kompilasi JIT / *parsing*) |

## Compatibility

Tabel berikut merangkum kompatibilitas sintaks komentar JavaScript terhadap berbagai mesin eksekusi dan teknologi terkait:

| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Semua Browser Modern & Lama** | Kompatibel Penuh | Didukung sejak versi awal JavaScript (ECMAScript 1st Edition, 1997). |
| **Node.js & Deno / Bun** | Kompatibel Penuh | Berfungsi identik pada seluruh *runtime* JavaScript sisi server. |
| **TypeScript** | Kompatibel Penuh | Mendukung sintaks komentar yang sama persis, ditambah direktif khusus seperti `// @ts-ignore`. |
| **Format JSON** | Tidak Kompatibel | Meskipun berasal dari sintaks objek JavaScript, spesifikasi standar JSON **melarang** penggunaan `//` maupun `/* */`. |

## Reference

* Refsnes Data. (2026). *JavaScript Comments*. W3Schools. https://www.w3schools.com/js/js_comments.asp