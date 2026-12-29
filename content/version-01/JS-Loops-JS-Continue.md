---
date: 2026-12-28T21:46:16+07:00
title: "JavaScript Loop Continue"
group: "JavaScript Dasar"
sorts: 90
terms: "programing"
owner: hasan sabiq
description: "Regarding the use of the `continue` statement to skip a single iteration of a loop in the JavaScript programming language"
---

## General

Dalam bahasa pemrograman JavaScript, pernyataan `continue` digunakan di dalam sebuah perulangan (*loop*) untuk **melewati satu iterasi** saat ini apabila suatu kondisi tertentu terpenuhi, lalu langsung melanjutkan eksekusi ke iterasi berikutnya.

Berbeda dengan pernyataan `break` yang menghentikan seluruh proses perulangan secara total, `continue` hanya melompati sisa baris kode pada putaran yang sedang berjalan dan membiarkan perulangan tetap berlangsung hingga selesai.

Secara umum, pernyataan `continue` dapat digunakan pada berbagai jenis perulangan di JavaScript, seperti `for`, `while`, `do...while`, `for...in`, dan `for...of`. Selain itu, JavaScript juga mendukung penggunaan `continue` bersama **label** untuk melompati iterasi pada perulangan luar saat bekerja dengan perulangan bersarang (*nested loop*).

## Attribute

Berikut adalah atribut, kata kunci, dan elemen sintaks utama yang berkaitan dengan pernyataan `continue` di JavaScript:

* `continue`: Kata kunci untuk mwlompati iterasi perulangan saat ini dan langsung berpindah ke iterasi selanjutnya.
* `continue labelName;`: Variasi sintaks untuk melewati iterasi pada perulangan tertentu yang diberi nama label (berguna pada perulangan bersarang).
* `for` / `while` / `do...while`: Struktur perulangan tempat pernyataan `continue` biasanya digunakan.
* `if`: Pernyataan kondisi yang umumnya dipasangkan dengan `continue` untuk menentukan kapansuatu iterasi harus dilewati.
* `console.log()`: Fungsi bawaan JavaScript untuk menampilkan hasil eksekusi ke konsol browser atau terminal Node.js.

## Example

Berikut adalah 5 contoh kode JavaScript sederhana yang berbeda untuk mengilustrasikan penggunaan pernyataan `continue`:

### code snipet 1

Melewati angka `3` dalam perulangan `for` dari `1` hingga `5`:

```javascript
for (let i = 1; i <= 5; i++) {
  if (i === 3) {
    continue;
  }
  console.log("Angka:", i);
}
// Output: 1, 2, 4, 5
```

### code snipet 2

Melewati bilangan genap sehingga hanya bilangan ganjil yang ditampilkan menggunakan `for`:

```javascript
for (let i = 1; i <= 7; i++) {
  if (i % 2 === 0) {
    continue;
  }
  console.log("Ganjil:", i);
}
// Output: 1, 3, 5, 7
```

### code snipet 3

Menggunakan `continue` di dalam perulangan `while` (pastikan variabel penghitung ditambah sebelum `continue` agar tidak terjadi *infinite loop*):

```javascript
let i = 0;

while (i < 5) {
  i++;
  if (i === 2) {
    continue;
  }
  console.log("Hitungan:", i);
}
// Output: 1, 3, 4, 5
```

### code snipet 4

Melewati item tertentu saat menelusuri isi array mengginakan perulangan `for...of`:

```javascript
const buah = ["Apel", "Jeruk", "Mangga", "Pisang"];

for (const item of buah) {
  if (item === "Jeruk") {
    continue;
  }
  console.log("Buah:", item);
}
// Output: Apel, Mangga, Pisang
```

### code snipet 5

Menggunakan `continue` dengan label (`loopLuar`) pada perulangan bersarang:

```javascript
loopLuar: for (let i = 1; i <= 3; i++) {
  for (let j = 1; j <= 3; j++) {
    if (i === 2 && j === 2) {
      continue loopLuar;
    }
    console.log(`i=${i}, j=${j}`);
  }
}
```

## Security and Privacy

Dalam penggunaan pernyataan `continue` di JavaScript, tedapat beberapa aspek stabilitas dan keamanan kode yang perlu diperhatikan:

* **Pencegahan Infinite Loop:** Pada perulangan `while` atau `do...while`, menempatkan `continue` sebelum pembaruan nilai variabel penghitung (`i++`) dapat menyebabkan perulangan berjalan tanpa henti (*infinite loop*), yang berpotensi membekukan browser atau menghabiskan sumber daya server (*Denial of Service*).
* **Keterbacaan dan Audit Logika:** Penggunaan `continue` secara berlebihan—terutama dengan label pada perulangan bersarang—dapat menyulitkan proses penelusuran kode dan berisiko menimbulkan celah logika (*logic bug*), misalnya mwlewati langkah validasi keamanan data secara tidak sengaja.

## Technical Summary

Secara teknis, ketika mesin JavaScript (seperti V8 di Chrome/Node.js) mengeksekusi pernyataan `continue`:
* Pada perulangan `for`, kontrol alur langsung melompat ke bagian **pembaruan** (*increment/update*, misalnya `i++`), lalu meng evaluasi kondisi kembali.
* Pada perulangan `while` dan `do...while`, kontrol alur langsung melompat ke **evaluasi kondisi**.
* Pernyataan `continue` hanya sah digunakan di dalam tubuh perulangan; menggunakannya di luar perulangan akan memicu *SyntaxError*.

## Spesifications

* **Bahasa:** JavaScript (ECMAScript)
* **Topik:** Kontrol Alur Perulangan (*Loop Control Statement*)
* **Sintaks Dasar:** `continue;` atau `continue label;`
* **Standar:** ECMAScript Language Specification (didukung sejak ES1)
* **Lingkungan Eksekusi:** Browser Web dan Runtime JavaScript (Node.js, Deno, Bun)

## Compability

Berikut adalah tabel kompatibilitas pernyataan `continue` JavaScript pada berbagai browser dan lingkungan eksekusi:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Kompatibel Penuh | Didukung sejak versi awal pada mesin V8. |
| **Mozilla Firefox** | Kompatibel Penuh | Didukung sejak versi awal pda mesin SpiderMonkey. |
| **Apple Safari** | Kompatibel Penuh | Didukung sejak versi awal pada mesin JavaScriptCore. |
| **Node.js / Deno / Bun** | Kompatibel Penuh | Berjalan secara native sebagai sintaks inti ECMAScript. |

## Reference

- W3Schools. (n.d.). *JavaScript continue*. W3Schools. https://www.w3schools.com/js/js_continue.asp
