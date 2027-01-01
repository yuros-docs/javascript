---
date: 2026-12-27T13:08:00+07:00
title: "JavaScript Function Bind"
group: "JavaScript"
sorts: 247
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of the JavaScript Function.prototype.bind() method, covering method borrowing, preserving 'this' in callbacks, partial application with fixed arguments, comparison with call() and apply(), and common mistakes with 5 custom code examples."
---

## General

Metode **`bind()`** di JavaScript memungkinkan sebuah objek untuk meminjam metode (*method borrowing*) dari objek lain—serupa dengan `call()` dan `apply()`. Perbedaan utamanya adalah **`bind()` tidak langsung mengeksekusi fungsi**, melainkan **mengembalikan fungsi baru** yang mengingat nilai `this` yang sudah ditetapkan sehingga bisa dipanggil di kemudian hari.

Selain mengunci nilai `this` (misalnya saat fungsi dijadikan *callback* pada `setTimeout()`), `bind()` juga dapat menerima argumen tambahan yang akan menjadi nilai tetap (*partial application*). Pemanggilan `bind()` tidak mengubah fungsi aslinya; setiap pemanggilan akan menciptakan fungsi baru yang independen.

## Attribute

- `functionName.bind(thisArg, arg1, arg2, ...)` : Sintaks dasar `bind()` yang mengembalikan fungsi baru dengan konteks `this` dan argumen awal yang telah ditetapkan.
- **Perbandingan dengan `call()` dan `apply()`:**
  - `call()` : Langsung memanggil fungsi dengan argumen terpisah.
  - `apply()` : Langsung memanggil fungsi dengan argumen berupa array.
  - `bind()` : Mengembalikan **fungsi baru** untuk dipanggil nanti.

## Example

Berikut adalah 5 contoh kode orisinal implementasi **`bind()`** di luar contoh bawaan W3Schools (*John/Paul/Ringo*, *Hege Nilsen*, *setTimeout display*, *multiply double*, dan *greetAnna*).

#### code snipet 1 — Mengunci Nilai `this` pada Fungsi Sapaan
Membuat fungsi baru yang selalu menggunakan objek `mahasiswa` sebagai konteks `this`:
```javascript
const mahasiswa = { nama: "Amelia", prodi: "Teknik Informatika" };

function perkenalan() {
  return `Halo, saya ${this.nama} dari ${this.prodi}.`;
}

const sapaAmelia = perkenalan.bind(mahasiswa);
console.log(sapaAmelia()); // Halo, saya Amelia dari Teknik Informatika.
```

#### code snipet 2 — *Method Borrowing* Antar Objek
Objek `motor` meminjam metode `infoKendaraan()` milik objek `mobil`:
```javascript
const mobil = {
  merek: "Toyota",
  tahun: 2024,
  infoKendaraan: function() {
    return `${this.merek} (${this.tahun})`;
  }
};

const motor = { merek: "Honda", tahun: 2025 };
const infoMotor = mobil.infoKendaraan.bind(motor);

console.log(infoMotor()); // Honda (2025)
```

#### code snipet 3 — Menjaga Nilai `this` di Dalam `setTimeout()`
Mencegah hilangnya konteks `this` saat metode objek dijalankan sebagai *callback*:
```javascript
const pengingat = {
  pesan: "Waktunya kumpul tugas!",
  tampilkan: function() {
    console.log(this.pesan);
  }
};

const tampilkanTerkunci = pengingat.tampilkan.bind(pengingat);
setTimeout(tampilkanTerkunci, 1000); // Waktunya kumpul tugas!
```

#### code snipet 4 — *Partial Application* dengan Argumen Tetap
Menetapkan parameter pajak secara tetap untuk membuat fungsi khusus perhitungan PPN:
```javascript
function hitungTotal(persenPajak, harga) {
  return harga + (harga * persenPajak);
}

const tambahPPN = hitungTotal.bind(null, 0.11);
console.log(tambahPPN(100000)); // 111000
```

#### code snipet 5 — `bind()` Tidak Mengubah Fungsi Asli
Setiap pemanggilan `bind()` menghasilkan fungsi terpisah dengan konteks `this` masing-masing:
```javascript
function cetakSkor() {
  return `Skor saat ini: ${this.skor}`;
}

const cetakPemain1 = cetakSkor.bind({ skor: 85 });
const cetakPemain2 = cetakSkor.bind({ skor: 95 });

console.log(cetakPemain1()); // Skor saat ini: 85
console.log(cetakPemain2()); // Skor saat ini: 95
```

## Security and Privacy

Kesalahan umum saat menggunakan `bind()` meliputi:
1. Mengira `bind()` langsung menjalankan fungsi (padahal hanya mengembalikan fungsi baru).
2. Lupa memanggil fungsi baru hasil kembalian `bind()`.
3. Menggunakan `bind()` secara berlebihan pada kasus sederhana yang sebenarnya cukup menggunakan pemanggilan fungsi biasa.

## Technical Summary

- `bind()` mengembalikan **fungsi baru** dengan nilai `this` yang terikat permanen dan tidak memodifikasi fungsi asli.
- Sangat efektif untuk *method borrowing*, menjaga konteks `this` pada *callback* (seperti `setTimeout`), dan menerapkan *partial application*.
- Berbeda dari `call()` dan `apply()` yang langsung mengeksekusi fungsi saat dipanggil.

## Spesifications

- **Bahasa / Standar:** JavaScript (ES5+)
- **Konsep:** `Function.prototype.bind()`, Method Borrowing, Callback Context, Partial Application

## Compability

| Fitur | Chrome / Edge / Firefox / Safari | Node.js | Internet Explorer |
| :--- | :--- | :--- | :--- |
| `Function.prototype.bind()` | Didukung penuh | Didukung penuh | Didukung mulai IE 9 |

## Reference

- W3Schools. (n.d.). *JavaScript Function bind()*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_function_bind.asp
- MDN Web Docs. (n.d.). *Function.prototype.bind()*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind
