---
date: 2026-12-28T12:00:00+07:00
title: "JavaScript Object Methods"
group: "JavaScript"
sorts: 115
terms: "programing"
owner: "Davina Shafa Malika"
description: "Functions inside JavaScript objects and the this keyword"
---

## General

**Method** adalah fungsi yang disimpan sebagai nilai properti objek. Method menggambarkan tindakan yang bisa dilakukan objek tersebut.

```javascript
const siswa = {
  namaDepan: "Rina",
  namaBelakang: "Putri",
  namaLengkap: function () {
    return this.namaDepan + " " + this.namaBelakang;
  }
};
```

### Kata Kunci `this`
Saat method dipanggil lewat objeknya, `this` merujuk ke objek tersebut. Jadi `this.namaDepan` berarti properti `namaDepan` milik `siswa`.

### Memanggil Method
Tulis tanda kurung untuk menjalankan method: `siswa.namaLengkap()`. Tanpa kurung, yang didapat adalah fungsinya itu sendiri.

### Menambahkan Method
Method bisa ditambahkan setelah objek dibuat dengan mengisi properti dengan sebuah fungsi. Di dalamnya juga bisa dipakai method bawaan seperti `toUpperCase()`.

```javascript
siswa.sapa = function () {
  return "HALO " + this.namaDepan.toUpperCase();
};
```

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Object Methods |
| Bahasa | JavaScript |
| Tingkat | Pemula |
| Prasyarat | Objek dan fungsi |
| Jalur materi | JS TUTORIAL → JS Objects → Object Methods |

## Example

###  code snipet 1: Luas Persegi Panjang
```javascript
const kotak = {
  panjang: 8,
  lebar: 5,
  luas() {
    return this.panjang * this.lebar;
  }
};
console.log(kotak.luas()); // 40
```

###  code snipet 2: Penghitung
```javascript
const penghitung = {
  nilai: 0,
  tambah() {
    this.nilai++;
  }
};
penghitung.tambah();
penghitung.tambah();
console.log(penghitung.nilai); // 2
```

###  code snipet 3: Menambah Method Baru
```javascript
const buku = { judul: "Laskar Pelangi" };

buku.judulKapital = function () {
  return this.judul.toUpperCase();
};
console.log(buku.judulKapital()); // LASKAR PELANGI
```

###  code snipet 4: Saldo Tabungan
```javascript
const tabungan = {
  saldo: 100000,
  tarik(jumlah) {
    if (jumlah > this.saldo) return "Saldo tidak cukup";
    this.saldo -= jumlah;
    return "Sisa saldo: " + this.saldo;
  }
};
console.log(tabungan.tarik(30000)); // Sisa saldo: 70000
```

###  code snipet 5: Total Keranjang Belanja
```javascript
const keranjang = {
  barang: [5000, 12000, 3000],
  total() {
    return this.barang.reduce((a, b) => a + b, 0);
  }
};
console.log(keranjang.total()); // 20000
```

## Security and Privacy

- Properti objek bisa diakses dan diubah dari luar. Data rahasia jangan disimpan di objek pada sisi browser.
- Method seperti `tarik()` sebaiknya juga memeriksa jumlah negatif atau bukan angka, dan transaksi nyata diproses di server.

## Technical Summary

- Nilai `this` bergantung pada cara fungsi dipanggil. Jika method dipisahkan dari objeknya, `this` tidak lagi merujuk ke objek itu.
- *Arrow function* tidak punya `this` sendiri, jadi kurang cocok untuk method yang memakai `this`.

## Spesifications

- Bahasa: JavaScript
- Standar: ECMAScript (ECMA-262)
- Pemasangan tambahan: tidak perlu

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Chrome, Firefox, Edge, Safari |
| Node.js | Ya | Di sisi server |
| TypeScript | Ya | Dengan tambahan tipe |
| JSON | Tidak | Method tidak ikut tersimpan |

## Reference

- Mozilla. (n.d.). *Method definitions*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Method_definitions
- W3Schools. (n.d.). *JavaScript object methods*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_object_methods.asp
