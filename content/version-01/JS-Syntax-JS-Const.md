---
date: 2026-12-27T09:00:00+07:00
title: "JavaScript Const"
group: JavaScript
sorts: 172
terms: "programing"
owner: Nur Adelia Sispa
description: "Explanation of const in JavaScript along with sample code."
---

## General

`const` adalah kata kunci yang digunakan untuk membuat variabel yang tidak bisa diisi ulang dengan nilai baru. `const` diperkenalkan pada ES6 (2015). Variabel `const` harus langsung diberi nilai saat dibuat dan tidak boleh dideklarasikan ulang dalam scope yang sama.

`const` memiliki block scope, artinya variabel hanya bisa digunakan di dalam blok `{}` tempat variabel tersebut dibuat. Jika isinya berupa array atau object, elemen dan propertinya masih bisa diubah. Namun, variabel tersebut tidak bisa diarahkan ke array atau object yang baru.

## Attribute

| Istilah | Penjelasan |
|---|---|
| Deklarasi | Proses membuat variabel. |
| Reassign | Mengisi ulang variabel dengan nilai baru. Tidak diperbolehkan pada `const`. |
| Redeclare | Membuat variabel baru dengan nama yang sama dalam scope yang sama. |
| Block scope | Variabel hanya berlaku di dalam blok `{}` tempat dibuat. |
| `TypeError` | Jenis error yang muncul ketika variabel `const` diisi ulang. |

## Example

Bentuk umum:

```javascript
const namaVariabel = nilai;
```

### code snipet 1

Total biaya transfer.

```javascript
const biayaAdmin = 2500;
const transfer = 100000;
console.log("Total: Rp" + (transfer + biayaAdmin));
```

Output

```
Total: Rp102500
```

### code snipet 2

Nomor mahasiswa tidak bisa diganti.

```javascript
const nim = "A001";
try {
    nim = "B002";
}   catch (error) {
    console.log(error.name);
}
console.log(nim);
```

Output:

```
TypeError
A001
```

### code snipet 3

Menambah jadwal kuliah.

```javascript
const jadwal = ["Senin"];
jadwal.push("Rabu");
console.log(jadwal.join(", "));
```

Output:

```
Senin, Rabu
```

### code snipet 4

Memperbarui jarak tempuh motor.

```javascript
const motor = { nama: "Motor Adel", km: 1000 };
motor.km = 1500;
console.log(motor.nama + ": " + motor.km + " km");
```

Output:

```
Motor Adel: 1500 km
```

### code snipet 5

Block scope pada menu makan.

```javascript
const menu = "Nasi goreng";
{
    const menu = "Mie ayam";
    console.log("Di dalam blok: " + menu);
}
console.log("Di luar blok: " + menu);
```

Output

```
Di dalam blok: Mie ayam
Di luar blok: Nasi goreng
```

## Security and Privacy

- `const` bukan fitur untuk mengamankan data. Isi object dan array yang dibuat menggunakan `const` masi bisa diubah.
- Jangan menyimpan kata sandi atau kunci rahasia di dalam `const` pada kode sisi browser karena informasi tersebut tetap bisa dilihat pengguna.

## Technical Summary

- Variabel `const` wajib diberi nilai saat deklarasi.
- Variabel `const` tidak bisa diisi ulang atau dideklarasikan ulang dalam scope yang sama.
- Variabel `const` tidak bisa digunakan sebelum deklarasinya dijalankan.
- Gunakan `const` jika variabel tidak perlu diarahkan ke nilai baru, dan gunakan `let` jika variabel perlu diisi ulang.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript 2015 (ES6) |
| Ekstensi file | '.js' |
| Jenis fitur | Deklarasi variabel |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Chrome | Ya | Didukung oleh browser Chrome. |
| Firefox | Ya | Didukung oleh browser Firefox. |
| Edge | Ya | Didukung oleh browser Edge. |
| Safari | Ya | Didukung oleh browser safari. |
| Node.js | Ya | Dapat digunakan untuk menjalankan JavaScript di sisi server. |

## Reference

- W3Schools. (n.d.). JavaScript const. https://www.w3schools.com/js/js_const.asp
