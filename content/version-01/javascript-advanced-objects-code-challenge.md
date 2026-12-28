---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Advanced Objects Code Challenge"
group: "JS Objects"
sorts: 275
terms: "programing"
owner: Leon Razan Armani
description: "Walkthrough and official solution for the JavaScript Advanced Objects code challenge (getters, Object.freeze, and Object.entries) accompanied by 5 verified code examples and outputs."
---

## General

Halaman *JavaScript Advanced Objects Code Challenge* menguji pemahaman fitur objek tingkat lanjut di JavaScript melalui tantangan praktis yang memadukan properti *getter*, pembekuan objek dengan `Object.freeze()`, dan iterasi pasangan kunci-nilai dengan `Object.entries()`.

### Instruksi Tantangan (Instructions)

Di dalam elemen `<script>`, selesaikan tiga langkah berikut:
1. Tambahkan sebuah *getter* bernama `description` pada objek `car` yang mengembalikan gabungan merek (`brand`) dan model (`model`).
2. Lindungi objek `car` menggunakan `Object.freeze()` **sebelum** baris yang mencoba mengubah nilai `year`.
3. Lakukan perulangan terhadap `Object.entries(car)` dan tambahkan tiap kunci beserta nilainya ke variabel `text` dengan `<br>` di setiap akhir baris.

Halaman web harus menampilkan:

```text
brand: Volvo
model: EX90
year: 2024
description: Volvo EX90
```

### Kode Awal (Starter Code)

```html
<!DOCTYPE html>
<html>
<body>

<h2>Advanced Objects</h2>
<p id="demo"></p>

<script>
const car = {
  brand: "Volvo",
  model: "EX90",
  year: 2024,
  // Step 1: add a getter here
};

// Step 2: protect the object

// This line tries to change the year
car.year = 2030;

let text = "";
// Step 3: Loop through the entries

document.getElementById("demo").innerHTML = text;
</script>

</body>
</html>
```

### Solusi Resmi (Solution) & Pembahasan

```html
<!DOCTYPE html>
<html>
<body>

<h2>Advanced Objects</h2>
<p id="demo"></p>

<script>
const car = {
  brand: "Volvo",
  model: "EX90",
  year: 2024,
  // Step 1: add a getter here
  get description() {
    return this.brand + " " + this.model;
  }
};

// Step 2: protect the object
Object.freeze(car);

// This line tries to change the year
car.year = 2030;

let text = "";
// Step 3: Loop through the entries
for (let [key, value] of Object.entries(car)) {
  text += key + ": " + value + "<br>";
}

document.getElementById("demo").innerHTML = text;
</script>

</body>
</html>
```

*Getter* `get description()` bersifat *enumerable* secara bawaan pada literal objek sehingga ikut terbaca oleh `Object.entries(car)` dan mengembalikan `"Volvo EX90"`. Pemanggilan `Object.freeze(car)` sebelum `car.year = 2030;` mencegah modifikasi sehingga `year` tetap `2024`.

## Attribute

Ringkasan fitur dan metode objek tingkat lanjut yang terkait dengan tantangan ini:

| Fitur / Metode | Fungsi | Keterangan |
| :--- | :--- | :--- |
| `get prop() { ... }` | Mendefinisikan properti terhitung (*getter*) | Diakses seperti properti biasa (`car.description`), bukan dipanggil sebagai fungsi |
| `set prop(v) { ... }` | Mendefinisikan *setter* untuk validasi saat penugasan | Mengontrol nilai sebelum disimpan ke properti internal |
| `Object.freeze(obj)` | Membekukan objek secara dangkal (*shallow freeze*) | Melarang tambah, hapus, maupun ubah nilai properti |
| `Object.seal(obj)` | Menyegel struktur objek | Melarang tambah/hapus properti, tetapi nilai properti lama tetap bisa diubah |
| `Object.entries(obj)` | Mengembalikan *array* pasangan `[key, value]` | Hanya mencakup properti *enumerable* milik sendiri (*own properties*) |
| `Object.fromEntries(iter)` | Membentuk objek baru dari *iterable* `[key, value]` | Kebalikan dari `Object.entries()`, sangat cocok untuk transformasi/filter objek |

## Example

### code snipet 1

**Penggunaan `getter` dan `setter` untuk Properti Terhitung dan Validasi**

```javascript
const mahasiswa = {
  namaDepan: "Leon",
  namaBelakang: "Armani",
  _ipk: 3.75,
  get namaLengkap() {
    return `${this.namaDepan} ${this.namaBelakang}`;
  },
  get ipk() {
    return this._ipk;
  },
  set ipk(nilaiBaru) {
    if (nilaiBaru >= 0 && nilaiBaru <= 4.0) {
      this._ipk = nilaiBaru;
    } else {
      console.log(`IPK ${nilaiBaru} tidak valid (harus 0.0 - 4.0)`);
    }
  }
};

console.log("Nama lengkap:", mahasiswa.namaLengkap);
mahasiswa.ipk = 3.92;
console.log("IPK valid   :", mahasiswa.ipk);
mahasiswa.ipk = 4.5;
console.log("IPK akhir   :", mahasiswa.ipk);
```

Output:
```text
Nama lengkap: Leon Armani
IPK valid   : 3.92
IPK 4.5 tidak valid (harus 0.0 - 4.0)
IPK akhir   : 3.92
```

### code snipet 2

**Melindungi Objek dengan `Object.freeze()` dan Mengecek `Object.isFrozen()`**

```javascript
const konfigurasi = {
  aplikasi: "Portal Akademik",
  versi: "2.1",
  port: 8080
};

Object.freeze(konfigurasi);

// Percobaan ubah, tambah, dan hapus properti diabaikan (non-strict mode)
konfigurasi.port = 9000;
konfigurasi.mode = "debug";
delete konfigurasi.versi;

console.log("Apakah frozen?:", Object.isFrozen(konfigurasi));
console.log("Aplikasi      :", konfigurasi.aplikasi);
console.log("Versi         :", konfigurasi.versi);
console.log("Port          :", konfigurasi.port);
console.log("Mode baru     :", konfigurasi.mode);
```

Output:
```text
Apakah frozen?: true
Aplikasi      : Portal Akademik
Versi         : 2.1
Port          : 8080
Mode baru     : undefined
```

### code snipet 3

**Iterasi Kunci dan Nilai Objek Menggunakan `Object.entries()`**

```javascript
const hargaMenu = {
  "Nasi Goreng": 22000,
  "Mie Ayam": 18000,
  "Es Teh": 6000
};

let total = 0;
for (const [menu, harga] of Object.entries(hargaMenu)) {
  console.log(`- ${menu}: Rp${harga}`);
  total += harga;
}
console.log(`Total seluruh menu: Rp${total}`);
```

Output:
```text
- Nasi Goreng: Rp22000
- Mie Ayam: Rp18000
- Es Teh: Rp6000
Total seluruh menu: Rp46000
```

### code snipet 4

**Perbedaan Perlindungan `Object.freeze()` vs `Object.seal()`**

```javascript
const objekFreeze = Object.freeze({ nama: "Laptop", stok: 10 });
const objekSeal = Object.seal({ nama: "Laptop", stok: 10 });

objekFreeze.stok = 5;
objekFreeze.warna = "Hitam";

objekSeal.stok = 5;
objekSeal.warna = "Hitam";
delete objekSeal.nama;

console.log("Object.freeze ->", objekFreeze);
console.log("Object.seal   ->", objekSeal);
console.log("isFrozen / isSealed:", Object.isFrozen(objekFreeze), "/", Object.isSealed(objekSeal));
```

Output:
```text
Object.freeze -> { nama: 'Laptop', stok: 10 }
Object.seal   -> { nama: 'Laptop', stok: 5 }
isFrozen / isSealed: true / true
```

### code snipet 5

**Memfilter Properti Objek dengan `Object.entries()` dan `Object.fromEntries()`**

```javascript
const nilaiUjian = {
  Kotlin: 88,
  Rust: 72,
  JavaScript: 95,
  HTML: 90,
  PHP: 68
};

const lulus = Object.fromEntries(
  Object.entries(nilaiUjian).filter(([matkul, nilai]) => nilai >= 75)
);

console.log("Mata kuliah dengan nilai >= 75:");
for (const [matkul, nilai] of Object.entries(lulus)) {
  console.log(`${matkul}: ${nilai}`);
}
```

Output:
```text
Mata kuliah dengan nilai >= 75:
Kotlin: 88
JavaScript: 95
HTML: 90
```

## Security and Privacy

- **Keterbatasan *shallow freeze*:** `Object.freeze()` hanya membekukan properti tingkat teratas; objek bersarang (*nested object*) di dalamnya masih dapat dimodifikasi kecuali dibekukan secara rekursif (*deep freeze*).
- **Mode *strict* untuk deteksi mutasi ilegal:** Dalam mode non-strict, percobaan mengubah properti objek beku gagal secara diam-diam. Aktifkan `"use strict"` agar pelanggaran langsung melempar `TypeError`.
- **Risiko XSS dengan `innerHTML`:** Jika nilai objek berasal dari pengguna, hindari menyuntikkannya langsung melalui `innerHTML` tanpa *escaping* atau gunakan konstruksi elemen DOM (`createElement` + `textContent`).

## Technical Summary

*Accessor properties* (`get`/`set`) memungkinkan komputasi dan validasi nilai secara transparan pada objek JavaScript. `Object.freeze()` menetapkan `writable: false` dan `configurable: false` pada seluruh properti sendiri serta mencegah penambahan properti baru (`preventExtensions`), sementara `Object.entries()` mempermudah konversi objek ke pasangan `[key, value]` untuk iterasi dan pemrosesan fungsional.

## Spesifications

- **Getters/Setters & `Object.freeze()` / `Object.seal()`:** ECMAScript 5.1 (ECMA-262, 5.1 Edition).
- **`Object.entries()`:** ECMAScript 2017 (ECMA-262, 8th Edition).
- **`Object.fromEntries()`:** ECMAScript 2019 (ECMA-262, 10th Edition).

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `get` / `set` & `Object.freeze()` | 6+ | 12+ | 4+ | 5.1+ | Semua versi |
| `Object.entries()` (ES2017) | 54+ | 14+ | 47+ | 10.1+ | 7.0+ |
| `Object.fromEntries()` (ES2019) | 73+ | 79+ | 63+ | 12.1+ | 12.0+ |

## Reference

- W3Schools. (n.d.). *JavaScript Advanced Objects Code Challenge*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_challenges_object_advanced.asp
