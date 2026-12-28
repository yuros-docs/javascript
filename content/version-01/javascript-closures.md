---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Closures"
group: "JS Functions"
sorts: 250
terms: "programing"
owner: Leon Razan Armani
description: "In-depth explanation of JavaScript closures, local and global scope, the counter dilemma, nested functions, and modern ES2022 private class fields with 5 code examples and outputs."
---

## General

Variabel di JavaScript berada pada **ruang lingkup lokal (*local scope*)** atau **ruang lingkup global (*global scope*)**. Sebuah **closure** terbentuk ketika suatu fungsi tetap mengingat variabel-variabel dari ruang lingkup luarnya (*outer/parent scope*), bahkan setelah fungsi luar tersebut selesai dieksekusi. Dengan *closure*, sebuah fungsi dapat memiliki variabel "privat" yang terlindungi.

### Variabel Lokal, Variabel Global, dan Masa Hidup Variabel

- **Variabel lokal** dideklarasikan di dalam fungsi, bersifat privat bagi fungsi tersebut, dibuat saat fungsi dipanggil, dan langsung dihapus saat eksekusi fungsi selesai:
  ```javascript
  function myFunction() {
    let a = 4;
    return a * a;
  }
  ```
- **Variabel global** dideklarasikan di luar fungsi, milik seluruh halaman web, dapat dibaca/diubah semua skrip pada halaman, dan bertahan sampai halaman ditutup. Variabel tanpa kata kunci (`var`, `let`, `const`) di dalam fungsi (mode non-strict) otomatis menjadi variabel global (`a = 4;`).
- Variabel global dan lokal bernama sama adalah dua variabel berbeda; mengubah salah satunya tidak memengaruhi yang lain.

### Dilema Penghitung (A Counter Dilemma)

1. Memakai variabel global `let counter = 0;` membuat `add()` bekerja, tetapi **kode lain mana pun di halaman bisa mengubah `counter` tanpa memanggil `add()`**.
2. Memindahkan `let counter = 0;` ke dalam `add()` gagal karena nilainya selalu di-reset ke `0` setiap kali `add()` dipanggil (sehingga selalu mengembalikan `1`).
3. Fungsi bersarang (*nested function*) memungkinkan fungsi dalam `plus()` mengakses `counter` milik fungsi induknya, namun kita butuh cara agar `counter = 0` hanya berjalan sekali dan `plus()` tetap dapat dipanggil dari luar — **di sinilah *closure* dibutuhkan**.

### Solusi dengan JavaScript Closures

```javascript
function myCounter() {
  let counter = 0;
  return function() {
    counter++;
    return counter;
  };
}
const add = myCounter();
add();
add();
add(); // Nilai counter sekarang adalah 3
```

Fungsi `myCounter()` hanya dijalankan sekali untuk mengatur `counter = 0`, lalu mengembalikan fungsi dalam ke `add`. Variabel `counter` tetap hidup di *parent scope* yang diingat oleh `add` dan hanya dapat diubah melalui pemanggilan `add()`.

### Kesimpulan & Alternatif Modern: Private Class Fields

Secara historis, *closure* digunakan untuk membuat variabel privat, mempertahankan *state* antar pemanggilan, mensimulasikan *block-scoping* sebelum `let`/`const`, serta menerapkan pola desain seperti *currying* dan *memoization*.

Sejak **ECMAScript 2022**, JavaScript menyediakan **private class fields** menggunakan awalan `#` yang menegakkan privasi sejati di dalam kelas:

```javascript
class Counter {
  #count = 0;

  increment() {
    this.#count++;
    return this.#count;
  }
}

const myCounter = new Counter();
myCounter.increment();
```

*Private class fields* lebih direkomendasikan di dalam *class* karena lebih sederhana dan merupakan standar resmi, sementara *closure* tetap sangat penting di luar *class* dan pada pola pemrograman fungsional.

### Latihan (Exercise)

**Soal:** Jika `function add() { let counter = 0; counter += 1; return counter; }` dipanggil tiga kali berturut-turut (`x = add();`), berapa nilai `x` (`3`, `0`, atau `1`)?  
**Jawaban:** **`1`** — karena variabel lokal `counter` selalu di-reset ke `0` di setiap pemanggilan fungsi.

## Attribute

Ringkasan konsep, cakupan, dan mekanisme privasi pada *Closures* dan alternatif modernnya:

| Konsep / Fitur | Ruang Lingkup / Masa Hidup | Kegunaan Utama |
| :--- | :--- | :--- |
| Variabel Lokal (`let`/`const` di fungsi) | Privat di dalam fungsi; dihapus setelah fungsi selesai | Menyimpan data sementara tanpa mencemari *global scope* |
| Variabel Global | Publik di seluruh halaman; hidup hingga halaman ditutup | Berbagi state lintas skrip (rawan bentrok & modifikasi liar) |
| *Nested Function* | Mengakses *scope* dirinya dan seluruh *scope* induk di atasnya | Membentuk enkapsulasi fungsi pembantu |
| **Closure** | Fungsi dalam tetap mengikat *parent scope* setelah induk selesai | Enkapsulasi variabel privat, *stateful function*, *currying*, *memoization* |
| **Private Class Field (`#field`)** | Hanya dapat diakses di dalam tubuh `class` (ES2022) | Privasi sejati (*true privacy*) yang ditegakkan oleh engine JS |

## Example

### code snipet 1

**Isolasi Variabel Lokal dan Global Bernama Sama**

```javascript
let nilai = 100; // Variabel di scope luar

function ubahLokal() {
  let nilai = 25; // Variabel lokal yang terpisah
  nilai += 10;
  return nilai;
}

console.log("Hasil dari fungsi (lokal):", ubahLokal());
console.log("Nilai di luar fungsi     :", nilai);
```

Output:
```text
Hasil dari fungsi (lokal): 35
Nilai di luar fungsi     : 100
```

### code snipet 2

**Beberapa Penghitung Independen Menggunakan Closure**

```javascript
function buatPenghitung(awal = 0) {
  let hitung = awal;
  return function () {
    hitung++;
    return hitung;
  };
}

const antreanA = buatPenghitung(0);
const antreanB = buatPenghitung(100);

console.log("Antrean A:", antreanA(), antreanA(), antreanA());
console.log("Antrean B:", antreanB(), antreanB());
```

Output:
```text
Antrean A: 1 2 3
Antrean B: 101 102
```

### code snipet 3

**Enkapsulasi Variabel Privat dengan Closure (Simulasi Dompet Digital)**

```javascript
function buatDompet(saldoAwal) {
  let saldo = saldoAwal; // Variabel privat di dalam closure

  return {
    setor(jumlah) {
      saldo += jumlah;
      return `Setor Rp${jumlah} -> Saldo: Rp${saldo}`;
    },
    tarik(jumlah) {
      if (jumlah > saldo) return "Saldo tidak mencukupi!";
      saldo -= jumlah;
      return `Tarik Rp${jumlah} -> Saldo: Rp${saldo}`;
    },
    cekSaldo() {
      return saldo;
    }
  };
}

const dompetLeon = buatDompet(50000);
console.log(dompetLeon.setor(25000));
console.log(dompetLeon.tarik(30000));
console.log("Akses langsung dompetLeon.saldo:", dompetLeon.saldo);
console.log("Akses via cekSaldo()           :", dompetLeon.cekSaldo());
```

Output:
```text
Setor Rp25000 -> Saldo: Rp75000
Tarik Rp30000 -> Saldo: Rp45000
Akses langsung dompetLeon.saldo: undefined
Akses via cekSaldo()           : 45000
```

### code snipet 4

**Pola Pemrograman Fungsional dengan Closure (*Currying* dan *Memoization*)**

```javascript
// Currying dengan closure
function buatDiskon(persen) {
  return function (harga) {
    return harga - (harga * persen) / 100;
  };
}

const diskonPelajar = buatDiskon(20);
console.log("Harga 100000 setelah diskon 20%:", diskonPelajar(100000));

// Memoization dengan closure
function buatKuadratMemo() {
  const cache = {};
  return function (n) {
    if (n in cache) {
      return `${cache[n]} (dari cache)`;
    }
    cache[n] = n * n;
    return `${cache[n]} (dihitung baru)`;
  };
}

const kuadrat = buatKuadratMemo();
console.log("kuadrat(7) ke-1:", kuadrat(7));
console.log("kuadrat(7) ke-2:", kuadrat(7));
```

Output:
```text
Harga 100000 setelah diskon 20%: 80000
kuadrat(7) ke-1: 49 (dihitung baru)
kuadrat(7) ke-2: 49 (dari cache)
```

### code snipet 5

**Alternatif Modern ES2022 — *Private Class Fields* (`#`)**

```javascript
class PenghitungSkor {
  #skor = 0;

  tambah(poin = 1) {
    this.#skor += poin;
    return this.#skor;
  }

  ambilSkor() {
    return this.#skor;
  }
}

const game = new PenghitungSkor();
console.log("Tambah 10:", game.tambah(10));
console.log("Tambah 5 :", game.tambah(5));
console.log("Skor akhir:", game.ambilSkor());
console.log("Properti publik game.skor:", game.skor);
```

Output:
```text
Tambah 10: 10
Tambah 5 : 15
Skor akhir: 15
Properti publik game.skor: undefined
```

## Security and Privacy

- **Enkapsulasi state internal:** *Closure* dan *private class fields* (`#`) melindungi variabel internal agar tidak dapat diubah sembarangan oleh skrip lain di halaman yang sama, mengurangi risiko kerusakan state dan manipulasi global.
- **Hindari variabel tanpa deklarasi:** Selalu gunakan `"use strict"` (atau ES Modules) agar kesalahan lupa menulis `let`/`const` tidak diam-diam membocorkan variabel ke ruang lingkup global.
- **Waspada kebocoran memori (*memory leak*):** Karena *closure* mempertahankan referensi ke *lexical environment* induknya selama fungsi dalam masih direferensikan (misalnya di *event listener*), hapus referensi yang tidak dipakai agar *garbage collector* dapat membebaskan memori.

## Technical Summary

*Closure* bekerja karena JavaScript menerapkan *lexical scoping*: setiap fungsi membawa referensi internal ke *Lexical Environment* tempat ia dibuat. Ketika fungsi dalam dikembalikan keluar dari fungsi induknya, variabel-variabel yang masih dirujuk tetap dipertahankan di memori *heap*. Untuk struktur berbasis kelas, *private class fields* (`#`) sejak ES2022 menawarkan enkapsulasi yang lebih eksplisit dan efisien.

## Spesifications

- **Closures & Lexical Environments:** ECMAScript Language Specification (ECMA-262 sejak ES1/ES3, diperkuat dengan `let`/`const` block scope di ES2015).
- **Private Class Fields (`#`):** ECMAScript 2022 Language Specification (ECMA-262, 13th Edition).

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Closures & Nested Functions | 1+ | 12+ | 1+ | 1+ | Semua versi |
| `let` & `const` (ES6) | 49+ | 12+ | 44+ | 10+ | 6.0+ |
| Private Class Fields `#` (ES2022) | 74+ | 79+ | 90+ | 14.1+ | 12.0+ |

## Reference

- W3Schools. (n.d.). *JavaScript Closures*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_function_closures.asp
