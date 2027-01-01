---
date: 2026-12-26T09:00:00+07:00
title: "JavaScript Function call"
group: "JavaScript"
sorts: 248
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to invoking JavaScript functions with an explicit this context using the Function.prototype.call() method."
---

## General
Metode `call()` digunakan untuk memanggil sebuah fungsi dengan menentukan nilai `this` secara eksplisit. Dengan `call()`, sebuah metode yang dimiliki oleh satu objek dapat dipinjam dan digunakan pada objek lain.

Sintaks dasarnya adalah `functionName.call(thisArg, arg1, arg2, ...)`. `thisArg` menjadi nilai `this` di dalam fungsi yang dipanggil, sedangkan argumen selanjutnya diteruskan ke fungsi secara berurutan dipisahkan koma.

Berbeda dengan `bind()` yang mengembalikan fungsi baru untuk dieksekusi nanti, `call()` langsung mengeksekusi fungsi saat itu juga. Jika argumen yang akan diteruskan berbentuk array, gunakan `apply()`.

## Attribute
Atribut dan komponen dalam penggunaan metode `call()`:

- **`Function.prototype.call(thisArg, ...args)`**: Metode pemanggil fungsi dengan konteks `this` kustom.
- **`thisArg`**: Objek yang akan dijadikan referensi `this` saat fungsi dieksekusi.
- **`...args`**: Daftar argumen yang diteruskan satu per satu (bukan array).
- **`this`**: Kata kunci yang merujuk ke objek konteks pemanggilan.
- **`bind()`**: Metode pembanding yang mengembalikan fungsi baru terikat `this`.
- **`apply()`**: Metode pembanding yang menerima argumen dalam bentuk array.
- **Constructor borrowing**: Teknik meminjam konstruktor induk dengan `Parent.call(this, ...)`.

## Example

###  code snipet 1

```javascript
const kucing = { nama: "Milo", suara: "Meong" };
const anjing = { nama: "Bobi", suara: "Guk Guk" };

function buatSuara() {
    return this.nama + " bersuara: " + this.suara;
}

console.log(buatSuara.call(kucing));
console.log(buatSuara.call(anjing));
```

Output:

```text
Milo bersuara: Meong
Bobi bersuara: Guk Guk
```

###  code snipet 2

```javascript
const persegi = {
    panjang: 5,
    lebar: 3,
    hitungLuas: function() {
        return this.panjang * this.lebar;
    }
};

const persegiPanjang = {
    panjang: 10,
    lebar: 4
};

console.log("Luas persegi: " + persegi.hitungLuas.call(persegi));
console.log("Luas persegi panjang (pinjam metode): " + persegi.hitungLuas.call(persegiPanjang));
```

Output:

```text
Luas persegi: 15
Luas persegi panjang (pinjam metode): 40
```

###  code snipet 3

```javascript
function formatAlamat(jalan, kota, provinsi) {
    return this.label + ": " + jalan + ", " + kota + ", " + provinsi;
}

const kantor = { label: "Kantor Pusat" };
const gudang = { label: "Gudang Timur" };

console.log(formatAlamat.call(kantor, "Jl. Merdeka No. 1", "Bandung", "Jawa Barat"));
console.log(formatAlamat.call(gudang, "Jl. Pelabuhan No. 9", "Surabaya", "Jawa Timur"));
```

Output:

```text
Kantor Pusat: Jl. Merdeka No. 1, Bandung, Jawa Barat
Gudang Timur: Jl. Pelabuhan No. 9, Surabaya, Jawa Timur
```

###  code snipet 4

```javascript
function Kendaraan(merek, tahun) {
    this.merek = merek;
    this.tahun = tahun;
}

function Mobil(merek, tahun, pintu) {
    Kendaraan.call(this, merek, tahun);
    this.pintu = pintu;
}

const avanza = new Mobil("Toyota", 2022, 5);
console.log(avanza.merek + " (" + avanza.tahun + ") - " + avanza.pintu + " pintu");
```

Output:

```text
Toyota (2022) - 5 pintu
```

###  code snipet 5

```javascript
function sapa() {
    return "Halo, saya " + this.nama;
}

const pengguna = { nama: "Dina" };

const hasilLangsung = sapa.call(pengguna);
console.log("Hasil call(): " + hasilLangsung);

const fungsiTertunda = sapa.bind(pengguna);
console.log("Tipe hasil bind(): " + typeof fungsiTertunda);
console.log("Hasil eksekusi bind(): " + fungsiTertunda());
```

Output:

```text
Hasil call(): Halo, saya Dina
Tipe hasil bind(): function
Hasil eksekusi bind(): Halo, saya Dina
```

## Security and Privacy
- **Penyalahgunaan Konteks `this`**: Meminjam metode dari prototipe bawaan (mis. `Array.prototype.slice.call(arguments)`) sebaiknya dilakukan hanya pada objek tepercaya untuk menghindari manipulasi properti.
- **Kebocoran Data Objek**: Saat memanggil fungsi dengan `call(obj)`, pastikan fungsi tidak mencetak atau mengirim properti sensitif dari `obj` ke pihak luar.

## Technical Summary
- `call()` langsung mengeksekusi fungsi dan mengembalikan nilai hasil fungsi tersebut.
- Pada mode non-strict, jika `thisArg` bernilai `null` atau `undefined`, `this` akan merujuk ke objek global (`window`/`globalThis`).
- Pada mode strict (`"use strict"`), `this` tetap `null` atau `undefined` sesuai `thisArg`.
- Argumen pada `call()` didaftarkan satu per satu, berbeda dengan `apply()` yang menerima array.
- `call()` umum dipakai untuk *constructor borrowing* dan peminjaman metode antar objek.

## Spesifications
- **Spesifikasi**: ECMAScript `Function.prototype.call` (ES1+).
- **Metode Terkait**: `apply(thisArg, argsArray)`, `bind(thisArg, ...args)`.
- **Nilai Kembali**: Hasil eksekusi fungsi target (bukan fungsi baru).

## Compability

| Fitur | Dukungan | Catatan |
|---|---|---|
| `Function.prototype.call` | Semua versi JS | Standar sejak ES1. |
| `Function.prototype.bind` | ES5+ | Mengembalikan fungsi baru terikat. |
| `Function.prototype.apply` | Semua versi JS | Menerima array argumen. |
| Arrow Function (`=>`) + `call()` | Tidak dapat mengubah `this` | Arrow function mengambil `this` dari *lexical scope*. |
| `Reflect.apply` | ES6+ | Alternatif fungsional untuk `call`/`apply`. |

## Reference

- W3Schools. (n.d.). *JavaScript function call()*. W3Schools. https://www.w3schools.com/js/js_function_call.asp
