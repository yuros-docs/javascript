---
date: 2026-12-27T09:00:00+07:00
title: "javascript style guide code challenge"
group: "JavaScript"
sorts: 165
terms: "programing"
owner: Ghina Tsawab
description: "Short coding exercises on JavaScript style conventions, covering naming, spacing, indentation, objects, conditionals, security, and compatibility."
---

## General

Panduan gaya (*style guide*) adalah kesepakatan cara menulis kode agar mudah dibaca dan dirawat. Latihan singkat ini menguji sejauh mana kita memahami cara menulis kode JavaScript yang rapi.

## Attribute

| Atribut | Aturan | Contoh |
|---|---|---|
| Penamaan | Variabel dan fungsi memakai camelCase | `namaSiswa`, `hitungLuas` |
| Konstanta tetap | Ditulis dengan huruf besar | `PI` |
| Spasi | Di sekitar operator dan setelah koma | `5000 + 2000` |
| Indentasi | 2 spasi, bukan tab | isi fungsi atau blok |
| Titik koma | Mengakhiri pernyataan sederhana | `let total = 7000;` |
| Kurung kurawal | Buka di akhir baris pertama, tutup di baris sendiri | `if (x) {` ... `}` |
| Panjang baris | Kurang dari 80 karakter | pecah baris setelah operator atau koma |

## Example

Setiap latihan menampilkan penulisan yang kurang rapi dan perbaikannya.

###  code snipet 1

**Penamaan variabel (camelCase)**

Kurang rapi:

```javascript
let Nama_siswa = "Budi";
```

Rapi:

```javascript
let namaSiswa = "Budi";
console.log(namaSiswa); // Budi
```

###  code snipet 2

**Spasi di sekitar operator**

Kurang rapi:

```javascript
let total=5000+2000;
```

Rapi:

```javascript
let total = 5000 + 2000;
console.log(total); // 7000
```

###  code snipet 3

**Indentasi dan kurung kurawal pada fungsi**

Kurang rapi:

```javascript
function luas(p,l)
{return p*l}
```

Rapi:

```javascript
function hitungLuas(panjang, lebar) {
  return panjang * lebar;
}
console.log(hitungLuas(4, 3)); // 12
```

###  code snipet 4

**Penulisan objek**

Kurang rapi:

```javascript
const Buku={Judul:"Algoritma",halaman:120}
```

Rapi:

```javascript
const buku = {
  judul: "Algoritma",
  halaman: 120
};
console.log(buku.judul); // Algoritma
```

###  code snipet 5

**Percabangan if-else**

Kurang rapi:

```javascript
const nilai = 80;
if(nilai>=75){console.log("Lulus")}else{console.log("Remedial")}
```

Rapi:

```javascript
const nilai = 80;
if (nilai >= 75) {
  console.log("Lulus");
} else {
  console.log("Remedial");
}
```

## Security and Privacy

- **Kode mudah ditinjau.** Gaya yang konsisten membantu menemukan celah keamanan saat *code review*.
- **Selalu pakai kurung kurawal.** Ini mencegah baris tambahan berada di luar blok `if` tanpa disadari.
- **Hindari `eval()`.** Menjalankan teks sebagai kode berisiko disusupi input berbahaya.
- **Tanpa rahasia di kode.** Jangan menulis kata sandi atau token di kode maupun komentar.
- **Data pribadi.** Gunakan data contoh, bukan data asli siswa atau pengguna.

## Technical Summary

- JavaScript membedakan huruf besar dan kecil, sehingga `buku` dan `Buku` adalah dua nama berbeda.
- Gaya penulisan seperti spasi dan indentasi umumnya tidak mengubah hasil program.
- Penyisipan titik koma otomatis (*ASI*) tidak selalu sesuai harapan, sehingga titik koma sebaiknya ditulis.
- Gunakan `const` untuk nilai yang tidak diganti dan `let` untuk nilai yang berubah.
- Alat seperti ESLint dan Prettier membantu memeriksa dan merapikan kode secara otomatis.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript (ECMAScript) |
| Standar | ECMA-262, ECMAScript 2026 (edisi ke-17) |
| Jenis materi | Konvensi penulisan kode |
| Ekstensi file | `.js` |

## Compability

| Teknologi | Dapat diterapkan | Catatan |
|---|---|---|
| Browser | Ya | Gaya tidak bergantung pada jenis browser |
| Node.js | Ya | Konvensi yang sama dapat dipakai |
| TypeScript | Ya | Ditambah aturan penamaan tipe |
| ESLint | Ya | Memeriksa pelanggaran aturan |
| Prettier | Ya | Merapikan format secara otomatis |

## Reference

- Ecma International. (2026). *ECMAScript 2026 language specification* (ECMA-262, 17th ed.). https://tc39.es/ecma262
- W3Schools. (n.d.). *JavaScript style guide*. https://www.w3schools.com/js/js_conventions.asp

