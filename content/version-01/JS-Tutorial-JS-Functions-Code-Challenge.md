---
date: 2026-12-28T08:00:00+07:00
title: "JS Functions Code Challenge"
group: "javascript"
sorts: 41
terms: "programing"
owner: Andini Aida Ramadhani
description: "Programming exercises and challenges to test understanding of declaring functions, passing parameters, and returning values in JavaScript."
---

## General

Halaman **JS Functions Code Challenge** dibuat untuk menguji kemampuan praktis dalam menyusun dan memanggil **fungsi (*function*)** di bahasa pemrograman JavaScript. Fungsi merupakan blok perintah yang dirancang untuk menjalankan tugas tertentu dan hanya dieksekusi saat dipanggil (*invoked*).

Berikut adalah bentuk dasar penulisan fungsi pada dokumentasi W3Schools:

```javascript
function myFunction(p1, p2) {
  return p1 * p2;
}
```

## Attribute

Komponen utama yang digunakan dalam menyelesaikan tantangan fungsi JavaScript meliputi:

1. **Kata Kunci `function`:** Mendeklarasikan blok fungsi beserta nama dan tanda kurung `()`.
2. **Parameter dan Argumen:** Parameter adalah nama variabel di dalam definisi fungsi (`p1, p2`), sedangkan argumen adalah nilai nyata yang dikirim saat fungsi dipanggil.
3. **Pernyataan `return`:** Menghentikan proses fungsi dan mengembalikan nilai hasil akhir ke bagian kode yang memanggilnya.
4. **Pemanggilan Fungsi:** Menuliskan nama fungsi beserta tanda kurung (contoh: `myFunction(4, 3)`).

## Example

Berikut adalah lima contoh penerapan fungsi di dalam JavaScript beserta hasil keluarannya:

### code snipet 1

```javascript
function kaliAngka(a, b) {
  return a * b;
}

let hasil = kaliAngka(6, 7);
console.log("Hasil perkalian:", hasil);
```

**Output:**
```text
Hasil perkalian: 42
```

### code snipet 2

```javascript
function sapaPengguna(nama) {
  return "Halo, " + nama + "! Selamat belajar JavaScript.";
}

console.log(sapaPengguna("Andini"));
```

**Output:**
```text
Halo, Andini! Selamat belajar JavaScript.
```

### code snipet 3

```javascript
function keCelcius(fahrenheit) {
  return (5 / 9) * (fahrenheit - 32);
}

console.log("Suhu dalam Celcius:", keCelcius(77));
```

**Output:**
```text
Suhu dalam Celcius: 25
```

### code snipet 4

```javascript
function cekGenap(angka) {
  return angka % 2 === 0 ? "Genap" : "Ganjil";
}

console.log("Angka 14 adalah:", cekGenap(14));
console.log("Angka 9 adalah:", cekGenap(9));
```

**Output:**
```text
Angka 14 adalah: Genap
Angka 9 adalah: Ganjil
```

### code snipet 5

```javascript
function hitungDiskon(harga, diskon = 10) {
  return harga - (harga * diskon / 100);
}

console.log("Harga setelah diskon default:", hitungDiskon(100000));
console.log("Harga setelah diskon 25%:", hitungDiskon(100000, 25));
```

**Output:**
```text
Harga setelah diskon default: 90000
Harga setelah diskon 25%: 75000
```

## Security and Privacy

Pengembang wajib memvalidasi setiap argumen yang masuk ke dalam fungsi sebelum diproses, terutama jika berasal dari masukan pengguna (*user input*). Parameter yang tidak disaring dapat memicu kerentanan *Cross-Site Scripting* (XSS) apabila nilai kembalian fungsi langsung disisipkan ke halaman HTML. Hindari pula menyimpan kunci API atau kredensial rahasia di dalam fungsi sisi klien (*client-side*) karena seluruh kode JavaScript dapat dilihat melalui *Developer Tools* peramban.

## Technical Summary

Di balik layar mesin JavaScript seperti **V8**, fungsi merupakan objek kelas satu (*first-class objects*) dari tipe `Function`. Setiap pemanggilan fungsi menciptakan *Execution Context* baru di dalam *Call Stack* untuk menyimpan variabel lokal dan parameter, yang kemudian dibersihkan oleh *Garbage Collector* setelah perintah `return` selesai dijalankan.

## Spesifications

* **Standar Bahasa:** ECMAScript (ES1 hingga ES2024+)
* **Tipe Objek:** `Function` (`typeof namaFungsi === "function"`)
* **Mekanisme Argumen:** *Pass-by-value* untuk tipe primitif dan *pass-by-sharing* untuk objek/array
* **Lingkup Variabel:** *Function Scope* (`var`) dan *Block Scope* (`let`, `const`)

## Compability

| Browser / Runtime | Dukungan Fungsi Standar & Default Parameter | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome (49+)** | Didukung Penuh | Mendukung fungsi standar dan parameter default ES6. |
| **Mozilla Firefox (15+)** | Didukung Penuh | Kompatibel penuh dengan seluruh fitur fungsi JavaScript. |
| **Apple Safari (10+)** | Didukung Penuh | Didukung secara native pada macOS dan iOS. |
| **Microsoft Edge (14+)** | Didukung Penuh | Mendukung standar ECMAScript modern. |
| **Node.js (6.0+)** | Didukung Penuh | Berjalan di lingkungan server-side V8 engine. |

## Reference

- Mozilla Developer Network. (2024). *Functions — JavaScript | MDN*. MDN Web Docs. https://mozilla.org
- Refsnes Data. (2024). *JavaScript Functions Code Challenge*. W3Schools. https://w3schools.com
