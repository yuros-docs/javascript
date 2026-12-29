---
date: 2026-12-26T04:33:00+07:00
title: "JS Versions - JS 2022"
group: "javascript"
sorts: 188
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation of ECMAScript 2022 features: at(), Object.hasOwn(), private class fields (#), Error cause, and RegExp /d."

---

## General

Dokumentasi ini memperagakan fitur-fitur baru dalam ECMAScript 2022 (ES13), yaitu pengambilan elemen array menggunakan indeks negatif, pengecekan properti objek, penggunaan field privat pada class, penyimpanan penyebab error, serta pengambilan indeks kecocokan regular expression.

## Attribute

- **Judul:** JavaScript Versions - JS 2022
- **Bahasa:** JavaScript
- **Standar:** ECMAScript 2022 (ES13)
- **Topik:** Fitur baru JavaScript 2022
- **Metode dan fitur:** `at()`, `Object.hasOwn()`, `#field`, `Error` dengan `cause`, dan flag `/d`
- **Output:** Hasil penggunaan fitur ES2022 melalui `console.log()`
- **Penulis:** Noya Shafana Meshia Ave
- **Tanggal:** 26 Desember 2026

## Example

Latihan 1–5 berikut menunjukkan penerapan fitur ECMAScript 2022 dalam JavaScript.

### Code Snippet 1: Array at()

```javascript
const buah = ["Apel", "Jeruk", "Mangga", "Pisang"];

console.log(buah.at(0), buah.at(-1));
```

**Output:**

```text
Apel Pisang
```

### Code Snippet 2: Object.hasOwn()

```javascript
const mahasiswa = {
    nama: "Noya",
    semester: 3
};

console.log(
    Object.hasOwn(mahasiswa, "nama"),
    Object.hasOwn(mahasiswa, "alamat")
);
```

**Output:**

```text
true false
```

### Code Snippet 3: Private Class Fields

```javascript
class Tabungan {
    #saldo = 0;

    setor(jumlah) {
        this.#saldo += jumlah;
    }

    cekSaldo() {
        return this.#saldo;
    }
}

const akun = new Tabungan();

akun.setor(50000);

console.log(akun.cekSaldo());
```

**Output:**

```text
50000
```

### Code Snippet 4: Error Cause

```javascript
try {
    throw new Error("Gagal memuat data", {
        cause: "Koneksi terputus"
    });
} catch (error) {
    console.log(error.message, error.cause);
}
```

**Output:**

```text
Gagal memuat data Koneksi terputus
```

### Code Snippet 5: RegExp /d

```javascript
const teks = "Belajar JavaScript";

const hasil = /Java/d.exec(teks);

console.log(
    "Awal: " + hasil.indices[0][0],
    "Akhir: " + hasil.indices[0][1]
);
```

**Output:**

```text
Awal: 8 Akhir: 12
```

## Security and Privacy

- `Object.hasOwn()` digunakan untuk memeriksa apakah suatu objek memiliki properti secara langsung, bukan mewarisinya dari prototype.
- Penggunaan `Object.hasOwn()` lebih aman dibandingkan pemanggilan `hasOwnProperty()` secara langsung pada objek yang mungkin tidak memiliki prototype atau memiliki properti dengan nama yang sama.
- Private field seperti `#saldo` membatasi akses langsung terhadap data dari luar class.
- Informasi sensitif seperti kata sandi dan token autentikasi tetap tidak boleh disimpan sembarangan dalam objek atau kode yang dapat diakses pihak lain.

## Technical Summary

- **`Array.prototype.at()`**: Mengambil elemen array berdasarkan indeks. Indeks negatif digunakan untuk menghitung posisi dari belakang array.
- **`Object.hasOwn()`**: Memeriksa apakah suatu objek memiliki properti tertentu secara langsung.
- **Private field (`#saldo`)**: Menyimpan properti privat dalam class sehingga tidak dapat diakses langsung dari luar class.
- **`Error` dengan `cause`**: Menyimpan penyebab awal terjadinya error melalui properti `cause`.
- **RegExp `/d`**: Menghasilkan informasi indeks awal dan akhir dari kecocokan pola regular expression melalui properti `indices`.
- **Rentang indeks `[start, end)`**: Indeks awal termasuk dalam rentang, sedangkan indeks akhir tidak termasuk.

## Specifications

- **Standar:** ECMAScript 2022 (ES13)
- **Bahasa pemrograman:** JavaScript
- **Fitur utama:** Array at(), Object.hasOwn(), Private Class Fields, Error Cause, dan RegExp /d
- **Lingkungan pengembangan:** Browser modern dan runtime JavaScript yang mendukung ES2022

## Compatibility

| Teknologi/Versi | Status | Catatan |
|---|---|---|
| ECMAScript 2022 (ES13) | Kompatibel | Standar yang memperkenalkan fitur-fitur tersebut. |
| Browser modern | Kompatibel | Fitur ES2022 didukung oleh browser modern. |
| Browser lama | Terbatas | Beberapa fitur memerlukan transpiler atau tidak didukung. |
| Node.js | Bergantung versi | Pastikan versi runtime mendukung seluruh fitur yang digunakan. |

## Reference

- Ecma International. (2022). *ECMAScript 2022 language specification*. https://tc39.es/ecma262/
- W3Schools. (n.d.). *JavaScript 2022*. https://www.w3schools.com/js/js_2022.asp
