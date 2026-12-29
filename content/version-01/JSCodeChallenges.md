---
date: 2026-12-29T09:00:00+07:00
title: "JavaScript Code Challenges"
group: "JavaScript"
sorts: 2
terms: "programing"
owner: Mutiara Rengganis
description: "Penjelasan code challenge JavaScript beserta contoh soal, kode, dan output-nya"
---

## General

**Code challenge** adalah latihan pemrograman interaktif. Peserta diberi sebuah tujuan, lalu menulis kode JavaScript untuk mencapainya. Latihan ini membantu menguji dan mempraktikkan materi yang sudah dipelajari, dari berbagai kategori.

## Attribute

| Atribut | Kegunaan |
|---|---|
| Tujuan (*goal*) | Hasil yang harus dicapai |
| Kode | Jawaban yang ditulis peserta |
| Output | Hasil setelah kode dijalankan |
| Kategori | Topik latihan, misalnya operator, percabangan, atau fungsi |

## Example

Soal pada contoh berikut adalah soal latihan buatan sendiri, bukan salinan dari W3Schools. Semua jawaban dijalankan dengan Node.js 22.24.0.

### code snipet 1: Variabel

**Tantangan:** simpan nama anggota dan jumlah pinjaman dalam variabel, lalu tampilkan. `const` dipakai untuk nilai yang tidak diganti, `let` untuk nilai yang bisa berubah.

```javascript
const nama = "Sinta";
let jumlahPinjam = 2;

console.log("Nama: " + nama);
console.log("Jumlah pinjam: " + jumlahPinjam);
```

Output:

```text
Nama: Sinta
Jumlah pinjam: 2
```

### code snipet 2: Operator

**Tantangan:** hitung denda keterlambatan dengan tarif Rp1.000 per hari.

```javascript
const hariTerlambat = 4;
const tarif = 1000;
const denda = hariTerlambat * tarif;

console.log("Denda: Rp" + denda);
```

Output:

```text
Denda: Rp4000
```

### code snipet 3: Percabangan

**Tantangan:** tampilkan status buku berdasarkan jumlah stok.

```javascript
const stok = 2;

if (stok > 0) {
  console.log("Buku tersedia");
} else {
  console.log("Buku habis dipinjam");
}
```

Output:

```text
Buku tersedia
```

### code snipet 4: Perulangan dan Array

**Tantangan:** tampilkan semua judul buku beserta nomor urutnya.

```javascript
const buku = ["Katalogisasi", "Klasifikasi", "Preservasi"];

for (let i = 0; i < buku.length; i++) {
  console.log((i + 1) + ". " + buku[i]);
}
```

Output:

```text
1. Katalogisasi
2. Klasifikasi
3. Preservasi
```

### code snipet 5: Fungsi

**Tantangan:** buat fungsi yang menjumlahkan seluruh angka di dalam *array*.

```javascript
function hitungTotal(daftar) {
  let total = 0;
  for (const angka of daftar) {
    total += angka;
  }
  return total;
}

console.log("Total buku: " + hitungTotal([3, 4, 5]));
```

Output:

```text
Total buku: 12
```

## Security and Privacy

- **Jangan memakai `eval()`:** menjalankan teks dari pengguna sebagai kode sangat berbahaya.
- **Data contoh:** gunakan data rekaan saat berlatih, bukan data pribadi asli.
- **Kode dari orang lain:** pahami isinya sebelum dijalankan, terutama di *console* browser.

## Technical Summary

- Pecah soal menjadi tiga bagian: masukan, proses, dan keluaran.
- Cocokkan output dengan tujuan soal, termasuk huruf besar, spasi, dan tanda baca.
- Uji juga kasus lain, misalnya stok bernilai 0 atau *array* kosong.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | JavaScript (ECMAScript) |
| Ekstensi berkas | `.js` |
| Tempat menjalankan | Browser atau Node.js |
| Diuji dengan | Node.js 22.24.0 |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser | Ya | Contoh dapat dijalankan di *console* |
| Node.js | Ya | Dipakai untuk menguji contoh |
| TypeScript | Ya | Sintaks JavaScript umumnya diterima |
| HTML | Ya | Melalui tag `<script>` |

## Reference

- Mozilla. (n.d.). *JavaScript guide*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
- W3Schools. (n.d.). *JavaScript code challenges*. https://www.w3schools.com/js/js_challenges.asp