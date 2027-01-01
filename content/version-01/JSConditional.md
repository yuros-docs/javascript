---
date: 2026-12-29T09:00:00+07:00
title: "JavaScript Conditionals"
group: "JavaScript"
sorts: 123
terms: "progaming"
owner: Mutiara Rengganis
description: "Penjelasan percabangan pada JavaScript Conditionals beserta contoh kode dan outputnya"
---

## General

**Conditional statement** (percabangan) membuat program menjalankan tindakan yang berbeda berdasarkan suatu kondisi, yang bernilai benar (`true`) atau salah (`false`).

Contohnya di perpustakaan: jika buku terlambat dikembalikan, anggota dikenai denda; jika tidak, tidak ada denda.

## Attribute

| Atribut | Kegunaan |
|---|---|
| `if` | Menjalankan kode jika kondisi benar |
| `else` | Menjalankan kode jika kondisi `if` salah |
| `else if` | Menguji kondisi baru jika kondisi sebelumnya salah |
| `switch` | Memilih satu dari banyak kemungkinan nilai |
| `case` | Satu pilihan di dalam `switch` |
| `break` | Menghentikan `switch` agar tidak lanjut ke `case` berikutnya |
| `default` | Dijalankan jika tidak ada `case` yang cocok |
| `? :` | *Ternary operator*, bentuk singkat dari `if...else` |

## Example

Semua contoh dijalankan dengan Node.js 22.24.0.

### code snipet 1: if

Pesan pertama hanya muncul jika kondisinya benar. Baris setelah blok `if` tetap dijalankan.

```javascript
let hariTerlambat = 3;

if (hariTerlambat > 0) {
  console.log("Buku terlambat dikembalikan");
}
console.log("Pemeriksaan selesai");
```

Output:

```text
Buku terlambat dikembalikan
Pemeriksaan selesai
```

### code snipet 2: if...else

Karena stok bernilai 0, kondisi `stok > 0` salah sehingga blok `else` yang dijalankan.

```javascript
let stok = 0;

if (stok > 0) {
  console.log("Buku tersedia");
} else {
  console.log("Buku sedang dipinjam");
}
```

Output:

```text
Buku sedang dipinjam
```

### code snipet 3: if...else if...else

Kondisi diperiksa dari atas. Hanya blok pertama yang bernilai benar yang dijalankan.

```javascript
let jumlahPinjam = 3;

if (jumlahPinjam === 0) {
  console.log("Belum ada pinjaman");
} else if (jumlahPinjam < 5) {
  console.log("Masih bisa meminjam");
} else {
  console.log("Kuota pinjam penuh");
}
```

Output:

```text
Masih bisa meminjam
```

### code snipet 4: switch

`switch` mencocokkan nilai dengan setiap `case`. Contoh ini memakai nomor klasifikasi Dewey (DDC).

```javascript
let kode = "020";

switch (kode) {
  case "000":
    console.log("Komputer, informasi, dan karya umum");
    break;
  case "020":
    console.log("Ilmu perpustakaan dan informasi");
    break;
  default:
    console.log("Kode belum terdaftar");
}
```

Output:

```text
Ilmu perpustakaan dan informasi
```

### code snipet 5: Ternary Operator

Bentuknya `kondisi ? nilaiJikaBenar : nilaiJikaSalah`.

```javascript
let hariTerlambat = 0;
let status = hariTerlambat > 0 ? "Kena denda" : "Tidak kena denda";

console.log(status);
```

Output:

```text
Tidak kena denda
```

## Security and Privacy

- **Pemeriksaan hak akses:** percabangan di browser dapat diubah oleh pengguna. Keputusan penting harus diperiksa lagi di server.
- **Gunakan `===`:** operator `==` mengubah tipe data secara otomatis dan dapat memberi hasil yang tidak diduga.
- **Validasi input:** periksa tipe dan rentang nilai sebelum dipakai sebagai kondisi.
- **Data pribadi:** hindari mencetak data anggota ke *console*.

## Technical Summary

- Nilai `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, dan `NaN` dianggap salah (*falsy*).
- `switch` membandingkan nilai secara ketat, seperti `===`.
- Tanpa `break`, eksekusi berlanjut ke `case` berikutnya (*fall-through*).
- *Ternary* cocok untuk pilihan sederhana. Untuk kondisi rumit, `if` lebih mudah dibaca.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript (ECMA-262) |
| Ekstensi berkas | `.js` |
| Diuji dengan | Node.js 22.24.0 |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser | Ya | Didukung semua browser umum |
| Node.js | Ya | Dipakai di sisi server |
| TypeScript | Ya | Sintaks percabangannya sama |
| HTML DOM | Ya | Untuk mengubah tampilan sesuai kondisi |

## Reference

- Ecma International. (n.d.). *ECMAScript language specification* (ECMA-262). https://tc39.es/ecma262/
- Mozilla. (n.d.). *Control flow and error handling*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling
- W3Schools. (n.d.). *JavaScript conditionals*. https://www.w3schools.com/js/js_conditionals.asp
