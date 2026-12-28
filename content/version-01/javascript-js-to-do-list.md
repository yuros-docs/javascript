---
date: 2026-12-25 22:00:00+07:00
title: "JavaScript To-Do List Project"
group: "JavaScript"
sorts: 130
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to building a JavaScript To-Do List application with array manipulation and localStorage persistence."
---

## General
Proyek **To-Do List** adalah latihan penerapan manipulasi array dan `localStorage` di JavaScript. Aplikasi memungkinkan pengguna menambah tugas, menampilkan daftar, menghapus tugas tertentu, dan menghapus semua tugas. Data disimpan sebagai array JSON di `localStorage` agar tetap ada saat halaman dimuat ulang.

Alur utama aplikasi:
1. Menyiapkan elemen HTML: input teks, tombol tambah, elemen daftar (`<ul>`), dan tombol hapus semua.
2. Menambah tugas baru ke array dengan `push()`, mengabaikan input kosong.
3. Menampilkan daftar dengan memperbarui DOM berdasarkan isi array.
4. Menghapus tugas berdasarkan indeks menggunakan `splice(i, 1)`.
5. Mengosongkan array untuk menghapus semua tugas.
6. Menyimpan array ke `localStorage` menggunakan `JSON.stringify()` dan memuatnya kembali dengan `JSON.parse()`.

## Attribute
Atribut dan metode utama yang digunakan dalam proyek ini:

- **`Array.push()`**: Menambahkan elemen ke akhir array.
- **`Array.splice(indeks, jumlah)`**: Menghapus elemen pada posisi tertentu.
- **`Array.map()` / `join()`**: Membentuk tampilan daftar atau menggabungkan elemen.
- **`localStorage.setItem(key, value)`**: Menyimpan data teks secara persisten di browser.
- **`localStorage.getItem(key)`**: Mengambil data teks dari `localStorage`.
- **`JSON.stringify()`**: Mengubah array/objek menjadi string JSON.
- **`JSON.parse()`**: Mengubah string JSON kembali menjadi array/objek.
- **`trim()`**: Menghapus spasi di awal dan akhir input.
- **DOM API (`getElementById`, `innerHTML`)**: Memperbarui tampilan halaman.

## Example

###  code snipet 1

```javascript
let pesertaWorkshop = [];

function daftarPeserta(nama) {
    if (nama.trim() === "") {
        console.log("Nama tidak boleh kosong!");
        return;
    }
    pesertaWorkshop.push(nama.trim());
    console.log("Peserta terdaftar: " + nama.trim());
}

daftarPeserta("Siti");
daftarPeserta("   ");
daftarPeserta("Rian");
console.log("Total peserta: " + pesertaWorkshop.length);
```

Output:

```text
Peserta terdaftar: Siti
Nama tidak boleh kosong!
Peserta terdaftar: Rian
Total peserta: 2
```

###  code snipet 2

```javascript
let antreanLoket = ["Dewi", "Budi", "Andi", "Tono"];

function hapusAntrean(indeks) {
    antreanLoket.splice(indeks, 1);
}

hapusAntrean(1);
console.log("Antrean tersisa: " + antreanLoket.join(", "));
```

Output:

```text
Antrean tersisa: Dewi, Andi, Tono
```

###  code snipet 3

```javascript
let nilaiSiswa = [85, 92, 78];

let daftarTampilan = nilaiSiswa
    .map((nilai, indeks) => `${indeks + 1}. Nilai: ${nilai}`)
    .join("\n");

console.log(daftarTampilan);
```

Output:

```text
1. Nilai: 85
2. Nilai: 92
3. Nilai: 78
```

###  code snipet 4

```javascript
let keranjangBelanja = ["Apel", "Jeruk", "Mangga"];

function kosongkanKeranjang() {
    keranjangBelanja = [];
    console.log("Keranjang dikosongkan. Jumlah item: " + keranjangBelanja.length);
}

console.log("Sebelum dikosongkan: " + keranjangBelanja.length + " item");
kosongkanKeranjang();
```

Output:

```text
Sebelum dikosongkan: 3 item
Keranjang dikosongkan. Jumlah item: 0
```

###  code snipet 5

```javascript
let poinLatihan = [10, 25, 15];

localStorage.setItem("poinLatihan", JSON.stringify(poinLatihan));

let dataMentah = localStorage.getItem("poinLatihan");
let poinDimuat = dataMentah !== null ? JSON.parse(dataMentah) : [];

let totalPoin = poinDimuat.reduce((jumlah, p) => jumlah + p, 0);
console.log("Isi array: " + poinDimuat.join(", "));
console.log("Total poin: " + totalPoin);
```

Output:

```text
Isi array: 10, 25, 15
Total poin: 50
```

## Security and Privacy
- **XSS via `innerHTML`**: Saat menampilkan input pengguna ke daftar, gunakan `textContent` atau lakukan escaping agar kode HTML/script berbahaya tidak tereksekusi.
- **Penyimpanan Sensitif**: Jangan menyimpan token, kata sandi, atau data pribadi sensitif di `localStorage` karena dapat diakses oleh JavaScript mana pun di domain yang sama.
- **Kuota `localStorage`**: Batas ukuran umumnya sekitar 5MB per origin; tangani error `QuotaExceededError` saat menyimpan data besar.

## Technical Summary
- `localStorage` hanya menyimpan string; array harus di-*serialize* dengan `JSON.stringify()` dan di-*deserialize* dengan `JSON.parse()`.
- Data `localStorage` terikat pada origin (protokol + domain + port) dan bertahan setelah browser ditutup.
- `splice(i, 1)` mengubah array asli (*in-place*) dan menggeser indeks elemen setelahnya.
- Selalu validasi input dengan `trim()` sebelum dimasukkan ke array.

## Spesifications
- **Spesifikasi**: HTML Living Standard (Web Storage API), ECMAScript Array Methods.
- **Kapasitas `localStorage`**: Umumnya 5MB–10MB per origin (bervariasi per browser).
- **Format Serialisasi**: JSON (RFC 8259).
- **Siklus Hidup**: Persisten hingga dihapus manual atau dibersihkan browser.

## Compability

| Fitur | Dukungan Browser | Catatan |
|---|---|---|
| `localStorage` | Semua browser modern | Tidak tersedia di Web Worker (gunakan IndexedDB). |
| `Array.splice()` | Semua versi JS | Standar ES1+. |
| `JSON.stringify/parse` | Semua browser modern (IE8+) | Standar ES5. |
| `Array.map()` / `reduce()` | Semua browser modern (IE9+) | Standar ES5. |
| Mode Privat / Incognito | Didukung | Data dihapus setelah sesi privat ditutup. |

## Reference

- W3Schools. (n.d.). *JavaScript project - To-do list*. W3Schools. https://www.w3schools.com/js/js_project_todo.asp
