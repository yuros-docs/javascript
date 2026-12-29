---
date: 2026-12-26T04:33:00+07:00
title: "JS Versions - JS 2018"
group: "javascript"
sorts: 184
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation of ECMAScript 2018 features: object spread/rest, Promise.finally(), for await...of, and named capture groups."

---

## General

Dokumentasi ini menampilkan fitur-fitur ECMAScript 2018 (ES9), yaitu penggabungan dan pengambilan sisa properti objek menggunakan spread/rest, penanganan proses Promise dengan finally(), iterasi asinkron menggunakan for await...of, serta penggunaan named capture groups pada regular expression.

## Attribute

- **Judul:** JavaScript Versions - JS 2018
- **Bahasa:** JavaScript
- **Standar:** ECMAScript 2018 (ES9)
- **Topik:** Fitur baru JavaScript 2018
- **Metode dan fitur:** Object Spread/Rest, Promise.prototype.finally(), for await...of, dan Named Capture Groups
- **Output:** Hasil penerapan fitur ES2018 melalui console.log()
- **Penulis:** Noya Shafana Meshia Ave
- **Tanggal:** 26 Desember 2026

## Example

Latihan 1–5 berikut menunjukkan penerapan fitur ECMAScript 2018 dalam JavaScript.

### Code Snippet 1: Object Spread

```javascript
const mahasiswa = {
    nama: "Noya",
    jurusan: "Ilmu Perpustakaan"
};

const tambahan = {
    semester: 3
};

const dataLengkap = {
    ...mahasiswa,
    ...tambahan
};

console.log(dataLengkap);
```

**Output:**

```text
{ nama: 'Noya', jurusan: 'Ilmu Perpustakaan', semester: 3 }
```

### Code Snippet 2: Object Rest

```javascript
const produk = {
    nama: "Kopi Susu",
    harga: 18000,
    stok: 25
};

const { nama, ...detail } = produk;

console.log(nama, detail);
```

**Output:**

```text
Kopi Susu { harga: 18000, stok: 25 }
```

### Code Snippet 3: Promise.finally()

```javascript
Promise.resolve("Data berhasil dimuat")
    .then(pesan => console.log(pesan))
    .catch(error => console.log(error))
    .finally(() => console.log("Proses selesai"));
```

**Output:**

```text
Data berhasil dimuat
Proses selesai
```

### Code Snippet 4: Asynchronous Iteration

```javascript
async function tampilkan() {
    const daftar = [
        Promise.resolve("Apel"),
        Promise.resolve("Jeruk"),
        Promise.resolve("Mangga")
    ];

    for await (const buah of daftar) {
        console.log(buah);
    }
}

tampilkan();
```

**Output:**

```text
Apel
Jeruk
Mangga
```

### Code Snippet 5: Named Capture Groups

```javascript
const pola = /(?<tahun>\d{4})-(?<bulan>\d{2})-(?<hari>\d{2})/;

const hasil = pola.exec("2026-12-25");

console.log(
    hasil.groups.tahun,
    hasil.groups.bulan,
    hasil.groups.hari
);
```

**Output:**

```text
2026 12 25
```

## Security and Privacy

- Object spread menghasilkan salinan dangkal (shallow copy), sehingga objek bertingkat di dalamnya masih dapat merujuk ke data yang sama.
- Hindari menyalin properti yang berisi informasi sensitif tanpa melakukan penyaringan terlebih dahulu.
- Object rest dapat digunakan untuk memisahkan properti tertentu dari objek, tetapi tidak otomatis mengamankan data yang tersisa.
- Penanganan Promise perlu memperhatikan kemungkinan terjadinya error agar proses aplikasi tetap terkendali.

## Technical Summary

- **Object Spread (`...obj`)**: Menggabungkan atau menyalin properti objek ke dalam objek baru.
- **Object Rest (`...detail`)**: Mengumpulkan sisa properti objek yang tidak diambil melalui destructuring.
- **`Promise.prototype.finally()`**: Menjalankan callback setelah Promise selesai, baik dalam kondisi fulfilled maupun rejected.
- **`for await...of`**: Melakukan iterasi terhadap asynchronous iterable dengan menunggu setiap nilai secara asinkron.
- **Named Capture Groups (`(?<name>...)`)**: Memberikan nama pada kelompok karakter yang ditangkap oleh regular expression sehingga dapat diakses melalui properti `groups`.

## Specifications

- **Standar:** ECMAScript 2018 (ES9)
- **Bahasa pemrograman:** JavaScript
- **Fitur utama:** Object Spread/Rest, Promise.finally(), Asynchronous Iteration, dan Named Capture Groups
- **Lingkungan pengembangan:** Browser modern dan runtime JavaScript yang mendukung ES2018

## Compatibility

| Teknologi/Versi | Status | Catatan |
|---|---|---|
| ECMAScript 2018 (ES9) | Kompatibel | Standar yang memperkenalkan fitur-fitur tersebut. |
| Browser modern | Kompatibel | Didukung secara luas oleh browser modern. |
| Browser lama | Terbatas | Beberapa fitur mungkin memerlukan transpiler atau tidak didukung. |
| Node.js | Bergantung versi | Pastikan runtime mendukung seluruh fitur yang digunakan. |

## Reference

- Ecma International. (2018). *ECMAScript 2018 language specification*. https://tc39.es/ecma262/2018/
- MDN Web Docs. (n.d.). *Object rest and spread*. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax
- W3Schools. (n.d.). *ECMAScript 2018*. https://www.w3schools.com/js/js_2018.asp
