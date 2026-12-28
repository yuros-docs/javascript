---
date: 2026-12-27T09:00:00+07:00
title: "JavaScript if"
group: "JavaScript"
sorts: 77
terms: "programing"
owner: Ghina Tsawab
description: "A guide to the if statement in JavaScript, covering basic conditions, nested if, the && operator, security considerations, and compatibility."
---

## General

Pernyataan `if` digunakan agar sebuah blok kode hanya dijalankan ketika syaratnya bernilai benar (`true`).

```javascript
if (syarat) {
  // dijalankan jika syarat benar
}
```

Jika syarat salah (`false`), blok dilewati dan nilai variabel tidak berubah. `if` boleh diletakkan di dalam `if` lain (*nested if*), tetapi terlalu banyak tingkatan membuat kode sulit dibaca.

## Attribute

| Atribut | Fungsi | Contoh |
|---|---|---|
| `if` | Menjalankan blok jika syarat benar (wajib huruf kecil) | `if (apel > 0) { }` |
| `( )` | Tempat menulis syarat | `(harga < 10000)` |
| `{ }` | Blok kode yang dijalankan | `{ console.log("Murah"); }` |
| `===` | Membandingkan nilai dan tipe | `buah === "Lemon"` |
| `>` `<` `>=` `<=` | Membandingkan besar nilai | `jeruk >= 10` |
| `!` | Membalik nilai boolean | `!busuk` |
| `&&` | Semua syarat harus benar | `apel > 0 && pir > 0` |
| *Nested if* | `if` di dalam `if` | `if (a) { if (b) { } }` |

## Example

Setiap `code snipet` memuat satu contoh dari tiap topik: (A) `if` dasar, (B) syarat tidak terpenuhi, (C) `if` bersarang, dan (D) operator `&&`. Tiap contoh dibungkus `{ }` agar nama variabel yang sama tidak bentrok.

###  code snipet 1

```javascript
// A. Stok apel
{
  let apel = 5;
  if (apel > 0) {
    console.log("Apel tersedia");
  }
}

// B. Anggur habis
{
  let anggur = 0;
  let status = "Habis";
  if (anggur > 0) {
    status = "Tersedia";
  }
  console.log(status);
}

// C. Apel merah manis
{
  let warna = "merah";
  let manis = true;
  if (warna === "merah") {
    if (manis) {
      console.log("Apel enak");
    }
  }
}

// D. Pisang layak jual
{
  let matang = true;
  let busuk = false;
  if (matang && !busuk) {
    console.log("Layak jual");
  }
}
```

Output:

```
Apel tersedia
Habis
Apel enak
Layak jual
```

###  code snipet 2

```javascript
// A. Warna pisang
{
  let pisang = "kuning";
  if (pisang === "kuning") {
    console.log("Pisang sudah matang");
  }
}

// B. Diskon melon
{
  let beli = 2;
  let diskon = 0;
  if (beli > 3) {
    diskon = 10;
  }
  console.log(diskon);
}

// C. Stok dan uang
{
  let stok = 3;
  let uang = 10000;
  if (stok > 0) {
    if (uang >= 5000) {
      console.log("Boleh beli");
    }
  }
}

// D. Berat jeruk
{
  let berat = 150;
  if (berat >= 100 && berat <= 200) {
    console.log("Jeruk ukuran sedang");
  }
}
```

Output:

```
Pisang sudah matang
0
Boleh beli
Jeruk ukuran sedang
```

###  code snipet 3

```javascript
// A. Harga mangga
{
  let harga = 8000;
  if (harga < 10000) {
    console.log("Mangga murah");
  }
}

// B. Alpukat mentah
{
  let matang = false;
  let pesan = "Simpan dulu";
  if (matang) {
    pesan = "Siap dimakan";
  }
  console.log(pesan);
}

// C. Ukuran semangka
{
  let berat = 4;
  if (berat > 1) {
    if (berat >= 3) {
      console.log("Semangka besar");
    }
  }
}

// D. Paket buah
{
  let apel = 2;
  let pir = 3;
  if (apel > 0 && pir > 0) {
    console.log("Paket lengkap");
  }
}
```

Output:

```
Mangga murah
Simpan dulu
Semangka besar
Paket lengkap
```

###  code snipet 4

```javascript
// A. Bonus jeruk
{
  let jeruk = 12;
  if (jeruk >= 10) {
    console.log("Dapat bonus 1 jeruk");
  }
}

// B. Uang kurang
{
  let uang = 5000;
  let belanja = "Batal";
  if (uang >= 7000) {
    belanja = "Beli pepaya";
  }
  console.log(belanja);
}

// C. Mangga untuk jus
{
  let buah = "Mangga";
  let matang = true;
  if (buah === "Mangga") {
    if (matang) {
      console.log("Bisa dibuat jus");
    }
  }
}

// D. Promo stroberi
{
  let hari = "Sabtu";
  let kotak = 2;
  if (hari === "Sabtu" && kotak >= 2) {
    console.log("Dapat promo");
  }
}
```

Output:

```
Dapat bonus 1 jeruk
Batal
Bisa dibuat jus
Dapat promo
```

###  code snipet 5

```javascript
// A. Semangka segar
{
  let segar = true;
  if (segar) {
    console.log("Semangka siap dijual");
  }
}

// B. Buah lain
{
  let buah = "Nanas";
  let rasa = "Belum diketahui";
  if (buah === "Lemon") {
    rasa = "Asam";
  }
  console.log(rasa);
}

// C. Member toko buah
{
  let member = true;
  let total = 60000;
  if (member) {
    if (total > 50000) {
      console.log("Gratis ongkir");
    }
  }
}

// D. Jus segar
{
  let adaBuah = true;
  let adaEs = true;
  let adaBlender = true;
  if (adaBuah && adaEs && adaBlender) {
    console.log("Jus siap dibuat");
  }
}
```

Output:

```
Semangka siap dijual
Belum diketahui
Gratis ongkir
Jus siap dibuat
```

## Security and Privacy

- **Validasi di server.** Syarat `if` di browser dapat diubah oleh pengguna. Pemeriksaan hak akses, harga, dan diskon harus diulang di server.
- **Gunakan `===`.** Operator `==` mengubah tipe secara otomatis sehingga dapat meloloskan nilai yang tidak diharapkan.
- **Hindari penugasan di syarat.** Menulis `=` alih-alih `===` membuat syarat memakai nilai hasil penugasan.
- **Data pribadi.** Jangan mencetak status member, kata sandi, atau token ke `console` pada aplikasi produksi.

## Technical Summary

- Syarat dinilai sebagai *truthy* atau *falsy*, tidak harus bertipe boolean.
- Nilai *falsy* yang umum: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, dan `NaN`.
- `&&` bersifat *short-circuit*: jika sisi kiri *falsy*, sisi kanan tidak dievaluasi.
- Gunakan `else` atau `else if` untuk jalur alternatif.
- Selalu gunakan `{ }` agar pasangan `if` dan `else` tidak membingungkan.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript (ECMAScript) |
| Standar | ECMA-262, ECMAScript 2026 (edisi ke-17) |
| Jenis konstruksi | Pernyataan percabangan (*conditional statement*) |
| Sintaks | `if (syarat) pernyataan` |
| Ekstensi file | `.js`, `.mjs` |

## Compability

| Teknologi | Dukungan `if` | Catatan |
|---|---|---|
| Google Chrome | Ya | Sejak versi 1 |
| Microsoft Edge | Ya | Sejak versi 12 |
| Mozilla Firefox | Ya | Sejak versi 1 |
| Safari | Ya | Dukungan penuh |
| Node.js | Ya | Untuk sisi server |
| Deno dan Bun | Ya | Untuk sisi server |
| TypeScript | Ya | Sintaks sama, dengan pemeriksaan tipe |

## Reference

- Ecma International. (2026). *ECMAScript 2026 language specification* (ECMA-262, 17th ed.). https://tc39.es/ecma262
- Mozilla. (n.d.). *if...else*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/if...else
