---
date: 2026-12-29T19:00:00+07:00
title: JavaScript Debugging
group: javascript
sorts: 34
terms: programing
owner: Ammadhita Aurelia Putri
description: An explanation of JavaScript debugging, including how to find and fix code errors, the use of the console and `console.log()`, and how to interpret error messages.
---

## General

Debugging merupakan proses mencari dan memperbaiki kesalahan atau bug yang terdapat dalam kode program. Kesalahan dalam pemrograman merupakan hal yang wajar terjadi, sehingga seorang programmer perlu memahami cara menemukan sumber masalah dengan tepat.

Kode JavaScript dapat mengalami kesalahan sintaks maupun kesalahan logika. Terkadang, kesalahan tersebut sulit diketahui karena program tidak menampilkan pesan atau tanda tertentu. Oleh karena itu, proses debugging dilakukan dengan memeriksa fakta, bukan sekadar menebak penyebab masalah.

Salah satu kebiasaan debugging yang baik adalah mengikuti tahapan **Read → Reproduce → Reduce → Fix**, yaitu membaca pesan kesalahan, mencoba mengulangi masalah, menyederhanakan kode menjadi contoh kecil, kemudian memperbaikinya.

## Attribute

Beberapa hal penting dalam proses debugging JavaScript antara lain:

- **JavaScript Debugger:** Peramban modern telah menyediakan debugger bawaan yang dapat digunakan untuk membantu menemukan kesalahan dalam kode.
- **Breakpoints:** Titik tertentu dalam kode yang digunakan untuk menghentikan sementara proses eksekusi agar programmer dapat memeriksa jalannya program.
- **Console:** Bagian pada browser yang menampilkan pesan dan kesalahan dari JavaScript. Console dapat dibuka menggunakan tombol F12, kemudian memilih menu Console.
- **console.log():** Perintah untuk menampilkan nilai atau pesan ke dalam Console sehingga programmer dapat mengetahui proses yang sedang dijalankan.
- **Pemeriksaan nilai dan tipe data:** Dilakukan untuk memastikan bahwa suatu variabel memiliki nilai dan tipe data yang sesuai dengan kebutuhan program.

### Jenis Pesan Kesalahan

Dua jenis kesalahan yang dijelaskan dalam materi ini adalah:

1. **ReferenceError:** Terjadi ketika nama variabel atau sesuatu yang dipanggil tidak ditemukan, biasanya karena salah penulisan atau variabel belum dideklarasikan.
2. **TypeError:** Terjadi ketika suatu nilai digunakan dengan cara yang tidak sesuai, misalnya mencoba membaca properti dari nilai `undefined` atau `null`.

Pesan kesalahan biasanya memberikan informasi mengenai nomor baris tempat masalah terjadi. Nomor tersebut dapat diklik melalui Console untuk langsung menuju bagian kode yang bermasalah.

### Checklist Debugging

Beberapa langkah yang dapat dilakukan ketika menemukan kesalahan dalam program adalah:

- Memeriksa Console untuk menemukan pesan kesalahan.
- Membaca pesan kesalahan dengan teliti.
- Menampilkan nilai variabel menggunakan `console.log()`.
- Menyederhanakan masalah menjadi contoh kode yang lebih kecil.
- Memperbaiki kesalahan satu per satu.

Selain itu, kesalahan yang sering dilakukan pemula adalah menggunakan operator `=` sebagai pengganti `==` atau `===` dalam kondisi `if`. Operator `=` digunakan untuk memberikan nilai, sedangkan `==` dan `===` digunakan untuk membandingkan nilai.

## Example

### Code Snippet 1 – Menampilkan Pesan Menggunakan console.log()

Perintah `console.log()` dapat digunakan untuk menampilkan pesan ke dalam Console browser. Cara ini membantu programmer memastikan bahwa suatu bagian kode berhasil dijalankan.

```javascript
console.log("Halo, selamat belajar JavaScript!");
```

**Output:**

```text
Halo, selamat belajar JavaScript!
```

### Code Snippet 2 – Memeriksa Perhitungan Variabel

`console.log()` dapat digunakan untuk memeriksa hasil perhitungan variabel sehingga programmer dapat mengetahui apakah proses pengolahan data sudah benar.

```javascript
let harga = 50000;
let jumlah = 3;
let total = harga * jumlah;

console.log("Total:", total);
```

**Output:**

```text
Total: 150000
```

### Code Snippet 3 – Memeriksa Perbedaan Angka dan String

Angka dan teks memiliki perilaku yang berbeda ketika digunakan dalam operasi penjumlahan. Pemeriksaan hasil menggunakan `console.log()` dapat membantu menemukan kesalahan dalam pengolahan nilai.

```javascript
let x = 5;
let y = "5";

console.log(x + y);
console.log(x + Number(y));
```

**Output:**

```text
55
10
```

Pada contoh pertama, angka dan teks digabungkan menjadi string `55`. Pada contoh kedua, nilai string diubah menjadi angka menggunakan `Number()` sehingga hasil penjumlahannya menjadi `10`.

### Code Snippet 4 – Menemukan ReferenceError dan TypeError

Contoh berikut menunjukkan dua jenis kesalahan yang dapat ditemukan melalui Console, yaitu `ReferenceError` dan `TypeError`.

```javascript
// ReferenceError
console.log(nilai);

// TypeError
let data;
console.log(data.length);
```

**Output:**

```text
ReferenceError: nilai is not defined

TypeError: Cannot read properties of undefined
```

Kesalahan pertama terjadi karena variabel `nilai` belum dideklarasikan, sedangkan kesalahan kedua muncul karena program mencoba membaca properti `length` dari variabel yang bernilai `undefined`.

### Code Snippet 5 – Memperbaiki Kesalahan Operator Perbandingan

Kesalahan dapat terjadi ketika programmer menggunakan operator penugasan `=` pada kondisi `if` yang seharusnya menggunakan operator perbandingan seperti `===`.

```javascript
let nilai = 10;

if (nilai = 5) {
  console.log("Kondisi terpenuhi");
}

if (nilai === 5) {
  console.log("Nilai sama dengan 5");
} else {
  console.log("Nilai tidak sama dengan 5");
}
```

**Output:**

```text
Kondisi terpenuhi
Nilai sama dengan 5
```

Pada bagian pertama, operator `=` mengubah nilai variabel menjadi `5`, bukan membandingkannya. Akibatnya, kondisi dianggap benar. Pada bagian kedua, operator `===` digunakan untuk membandingkan nilai sehingga hasilnya sesuai dengan nilai variabel setelah perubahan.

## Security and Privacy

Dalam proses debugging, hindari menampilkan informasi pribadi atau data rahasia melalui `console.log()` karena pesan tersebut dapat terlihat melalui Console browser.

## Technical Summary

Debugging adalah proses menemukan, memeriksa, dan memperbaiki kesalahan dalam kode JavaScript. Proses ini dapat dilakukan dengan bantuan debugger bawaan browser, Console, `console.log()`, dan pemeriksaan pesan kesalahan. Programmer juga perlu memahami perbedaan antara kesalahan `ReferenceError` dan `TypeError`, serta menghindari kesalahan penggunaan operator dalam kondisi program.

## Spesifications

| Komponen | Keterangan |
|---|---|
| Debugging | Proses mencari dan memperbaiki kesalahan dalam kode program. |
| JavaScript Debugger | Fitur bawaan browser untuk membantu menemukan kesalahan. |
| Breakpoints | Titik untuk menghentikan sementara eksekusi kode. |
| Console | Tempat menampilkan pesan dan kesalahan JavaScript. |
| `console.log()` | Perintah untuk menampilkan nilai atau pesan ke Console. |
| `ReferenceError` | Kesalahan karena nama variabel atau sesuatu yang dipanggil tidak ditemukan. |
| `TypeError` | Kesalahan karena suatu nilai digunakan dengan cara yang tidak sesuai. |
| `=` | Operator untuk memberikan nilai pada variabel. |
| `==` dan `===` | Operator untuk membandingkan nilai. |

## Compability

Berikut beberapa browser yang menyediakan akses ke alat debugging melalui menu pengembangnya:

| Browser | Cara Membuka Console |
|---|---|
| Chrome | More tools → Developer tools → Console |
| Firefox | Web Developer → Web Console |
| Edge | Developer Tools → Console |
| Opera | Developer → Developer tools → Console |
| Safari | Preferences → Advanced → Enable Show Develop menu → Show Error Console |

Pada umumnya, debugging dapat diaktifkan menggunakan tombol F12, kemudian memilih menu Console pada alat pengembang browser.

## Reference

W3Schools. (n.d.). *JavaScript debugging*. https://www.w3schools.com/js/js_debugging.asp
