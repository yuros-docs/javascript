---
date: 2026-12-29T10:42:00+07:00
title: "JavaScript Type Coercion"
group: ""
sorts: 1
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Penjelasan tentang perubahan tipe data otomatis (type coercion) dalam JavaScript, aturan dasarnya, dan contoh penerapannya."
---

## General

**Type coercion** adalah proses ketika JavaScript secara otomatis mengubah suatu nilai dari satu tipe data ke tipe data lain agar nilai tersebut dapat digunakan dalam sebuah operasi. Proses ini biasanya terjadi saat program menggabungkan atau mengoperasikan nilai yang memiliki tipe berbeda.

JavaScript memiliki aturan coercion yang bergantung pada operator yang digunakan. Karena itu, hasil operasi terkadang tidak sesuai dengan dugaan programmer. Contohnya, operator `+` dapat menggabungkan nilai menjadi teks, sedangkan operator `-` akan berusaha mengubah nilai menjadi angka.

Type coercion berbeda dengan **type conversion**. Coercion berlangsung secara otomatis oleh JavaScript, sedangkan conversion dilakukan secara sengaja oleh programmer, misalnya dengan `Number()` atau `String()`.

## Attribute

Berikut beberapa karakteristik penting dari type coercion:

| Karakteristik | Penjelasan |
|---|---|
| Automatic conversion | JavaScript mengubah tipe data secara otomatis ketika diperlukan oleh suatu operasi. |
| String coercion | Operator `+` akan menghasilkan penggabungan teks jika salah satu operand berupa string. |
| Numeric coercion | Operator aritmetika seperti `-`, `*`, `/`, dan `%` umumnya mengubah operand menjadi angka. |
| Boolean coercion | Nilai diubah menjadi `true` atau `false` dalam konteks logika, misalnya kondisi `if`. |
| Loose equality (`==`) | Membandingkan nilai setelah JavaScript mencoba menyamakan tipe datanya. |
| Strict equality (`===`) | Membandingkan nilai sekaligus tipe datanya tanpa coercion. |
| NaN | Hasil khusus yang muncul ketika suatu nilai gagal dikonversi menjadi angka yang valid. |

### Jenis nilai Boolean

- **Falsy**: `0`, `""`, `null`, `undefined`, `NaN`, dan `false`.
- **Truthy**: nilai lainnya, termasuk objek kosong (`{}`) dan array kosong (`[]`).

## Example

Contoh berikut menggunakan situasi sederhana yang berbeda dari contoh pada sumber.

### code snipet 1 — Penggabungan teks

```javascript
let nama = "Rina";
let nomorKelas = 3;

let identitas = nama + nomorKelas;
console.log(identitas); // Rina3
```

**Penjelasan:** Karena salah satu nilai berupa string, angka `3` diubah menjadi teks. Operator `+` kemudian menggabungkan keduanya.

### code snipet 2 — Operasi pengurangan

```javascript
let jumlahBarang = "12";
let barangTerjual = 4;

let sisaBarang = jumlahBarang - barangTerjual;
console.log(sisaBarang); // 8
```

**Penjelasan:** Operator pengurangan membuat JavaScript mengubah string `"12"` menjadi angka sebelum menghitung.

### code snipet 3 — Pemeriksaan nilai dalam kondisi

```javascript
let namaPengguna = "Dewi";

if (namaPengguna) {
  console.log("Nama pengguna tersedia");
} else {
  console.log("Nama pengguna kosong");
}
```

**Penjelasan:** String yang tidak kosong termasuk nilai truthy, sehingga kondisi `if` dijalankan.

### code snipet 4 — Perbandingan dengan loose equality

```javascript
let kodePos = 40123;
let inputKode = "40123";

console.log(kodePos == inputKode); // true
```

**Penjelasan:** Operator `==` melakukan coercion sehingga angka dan string tersebut dapat dibandingkan sebagai nilai yang setara. Untuk pemeriksaan yang lebih ketat, gunakan `===`.

### code snipet 5 — Konversi angka yang tidak valid

```javascript
let hargaTiket = "gratis";
let biayaTambahan = 5000;

let total = hargaTiket - biayaTambahan;
console.log(total); // NaN
```

**Penjelasan:** Teks `"gratis"` tidak dapat diubah menjadi angka yang valid. Akibatnya, operasi menghasilkan `NaN`.

## Security and Privacy

Type coercion bukan mekanisme keamanan. Namun, coercion yang tidak diperhatikan dapat menimbulkan kesalahan logika, misalnya ketika program memeriksa input pengguna atau menentukan hak akses berdasarkan nilai tertentu.

Beberapa langkah untuk mengurangi risiko kesalahan:

- Validasi input sebelum digunakan dalam perhitungan atau keputusan program.
- Gunakan `Number()` atau `String()` jika konversi tipe data memang diinginkan.
- Pilih `===` dan `!==` untuk membandingkan nilai beserta tipe datanya.
- Periksa hasil konversi angka menggunakan `Number.isNaN()` bila diperlukan.
- Jangan menganggap bahwa nilai dari formulir atau sumber eksternal sudah memiliki tipe data yang benar.

## Technical Summary

Type coercion merupakan perilaku bawaan JavaScript yang mengubah tipe nilai secara implisit. Aturannya bergantung pada konteks operasi:

- `+`: dapat melakukan penggabungan string.
- `-`, `*`, `/`, `%`: umumnya memaksa nilai menjadi angka.
- Kondisi logika: mengevaluasi nilai sebagai truthy atau falsy.
- `==`: membandingkan setelah kemungkinan konversi tipe.
- `===`: membandingkan tanpa mengubah tipe data.

Pola yang lebih mudah diprediksi adalah melakukan konversi secara eksplisit dan menggunakan perbandingan strict.

```javascript
let inputJumlah = "25";
let jumlah = Number(inputJumlah);

if (!Number.isNaN(jumlah) && jumlah === 25) {
  console.log("Jumlah valid");
}
```

## Spesifications

| Aspek | Keterangan |
|---|---|
| Teknologi | JavaScript |
| Konsep | Type coercion atau konversi tipe implisit |
| Lingkup | Operasi aritmetika, penggabungan string, kondisi Boolean, dan perbandingan |
| Proses | Dilakukan otomatis oleh JavaScript berdasarkan aturan operator dan konteks |
| Konversi eksplisit | Dapat dilakukan dengan fungsi seperti `Number()`, `String()`, dan `Boolean()` |
| Nilai hasil konversi angka tidak valid | `NaN` |
| Operator perbandingan | `==`, `!=`, `===`, dan `!==` |

## Compability

Type coercion merupakan bagian dari perilaku inti JavaScript. Konsep ini dapat dijumpai pada lingkungan yang menjalankan JavaScript.

| Lingkungan/Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| Browser modern | Didukung | JavaScript dijalankan oleh mesin JavaScript pada browser. |
| Node.js | Didukung | Aturan coercion JavaScript berlaku ketika menjalankan program di Node.js. |
| Deno | Didukung | Deno menjalankan JavaScript dan mengikuti aturan bahasa JavaScript. |
| Bun | Didukung | Runtime Bun mendukung JavaScript beserta perilaku coercion-nya. |
| TypeScript | Didukung saat runtime | TypeScript dikompilasi menjadi JavaScript; coercion tetap mengikuti aturan JavaScript ketika program dijalankan. |

## Reference

- https://www.w3schools.com/js/js_type_coercion.asp
