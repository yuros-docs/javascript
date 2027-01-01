---
date: 2026-12-29T09:00:00+07:00
title: "Javascript object display"
group: "JavaScript"
sorts: 113
terms: "programming"
owner: Ghina Tsawab
description: "A guide to displaying JavaScript objects using property access, for...in, Object.values, Object.entries, and JSON.stringify."
---
 
## General
 
Jika sebuah objek diubah menjadi teks secara langsung, hasilnya `[object Object]`, bukan isinya. Untuk melihat isinya, ada beberapa cara:
 
1. **Memanggil properti satu per satu**, misalnya `buah.nama`.
2. **Perulangan `for...in`** untuk menelusuri semua properti. Gunakan `buah[x]`, bukan `buah.x`, karena `x` adalah variabel perulangan.
3. **`Object.values()`** untuk mengubah nilai properti menjadi array.
4. **`Object.entries()`** untuk mengambil pasangan nama dan nilai properti, cocok dipakai dengan `for...of`.
5. **`JSON.stringify()`** untuk mengubah objek menjadi teks berformat JSON.
 
## Attribute
 
| Atribut | Fungsi | Contoh |
|---|---|---|
| `objek.properti` | Mengakses properti (notasi titik) | `buah.nama` |
| `objek["properti"]` | Mengakses properti (notasi kurung siku) | `buah["nama"]` |
| `for...in` | Menelusuri nama properti | `for (let x in buah)` |
| `Object.values()` | Menghasilkan array nilai | `Object.values(buah)` |
| `Object.entries()` | Menghasilkan array pasangan nama dan nilai | `Object.entries(buah)` |
| `JSON.stringify()` | Mengubah objek menjadi teks JSON | `JSON.stringify(buah)` |
| `replacer` | Memilih atau mengubah properti | `["nama", "asal"]` |
| `space` | Mengatur indentasi | `JSON.stringify(buah, null, 2)` |
 
## Example
 
Setiap `code snippet` memuat satu contoh dari tiap cara: (A) memanggil properti, (B) `for...in`, (C) `Object.values()`, (D) `Object.entries()`, dan (E) `JSON.stringify()`. Tiap contoh dibungkus `{ }` agar nama variabel yang sama tidak bentrok.
 
###  code snippet 1
 
```javascript
// A. Buah apel
{
  let buah = { nama: "Apel", warna: "merah" };
  console.log(buah.nama + ", " + buah.warna);
}
 
// B. Semua nilai
{
  let buah = { nama: "Anggur", warna: "ungu" };
  for (let x in buah) {
    console.log(buah[x]);
  }
}
 
// C. Menjadi teks
{
  let buah = { nama: "Apel", warna: "hijau" };
  console.log(Object.values(buah).toString());
}
 
// D. Daftar stok
{
  let stok = { apel: 3, pir: 2 };
  for (let [nama, jumlah] of Object.entries(stok)) {
    console.log(nama + ": " + jumlah);
  }
}
 
// E. Objek sederhana
{
  let buah = { nama: "Apel", harga: 3000 };
  console.log(JSON.stringify(buah));
}
```
 
Output:
 
```text
Apel, merah
Anggur
ungu
Apel,hijau
apel: 3
pir: 2
{"nama":"Apel","harga":3000}
```
 
###  code snippet 2
 
```javascript
// A. Harga mangga
{
  let buah = { nama: "Mangga", harga: 8000 };
  console.log("Harga " + buah.nama + ": " + buah.harga);
}
 
// B. Nama dan nilai
{
  let buah = { nama: "Pir", harga: 5000 };
  for (let x in buah) {
    console.log(x + ": " + buah[x]);
  }
}
 
// C. Pemisah sendiri
{
  let keranjang = { a: "Mangga", b: "Salak" };
  console.log(Object.values(keranjang).join(" & "));
}
 
// D. Daftar harga
{
  let harga = { mangga: 8000, melon: 15000 };
  for (let [buah, h] of Object.entries(harga)) {
    console.log(`${buah} Rp${h}`);
  }
}
 
// E. Objek berisi array
{
  let toko = { buah: ["Apel", "Jeruk"] };
  console.log(JSON.stringify(toko));
}
```
 
Output:
 
```text
Harga Mangga: 8000
nama: Pir
harga: 5000
Mangga & Salak
mangga Rp8000
melon Rp15000
{"buah":["Apel","Jeruk"]}
```
 
###  code snippet 3
 
```javascript
// A. Template literal
{
  let buah = { nama: "Jeruk", jumlah: 6 };
  console.log(`${buah.nama} ada ${buah.jumlah}`);
}
 
// B. Digabung jadi satu teks
{
  let buah = { a: "Apel", b: "Jeruk", c: "Kiwi" };
  let teks = "";
  for (let x in buah) {
    teks += buah[x] + " ";
  }
  console.log(teks);
}
 
// C. Total harga
{
  let harga = { apel: 3000, jeruk: 2000 };
  let total = 0;
  for (let h of Object.values(harga)) {
    total += h;
  }
  console.log(total);
}
 
// D. Buah yang habis
{
  let stok = { apel: 0, jeruk: 4 };
  for (let [buah, n] of Object.entries(stok)) {
    if (n === 0) console.log(buah + " habis");
  }
}
 
// E. Array objek
{
  let daftar = [{ nama: "Kiwi" }, { nama: "Pir" }];
  console.log(JSON.stringify(daftar));
}
```
 
Output:
 
```text
Jeruk ada 6
Apel Jeruk Kiwi 
5000
apel habis
[{"nama":"Kiwi"},{"nama":"Pir"}]
```
 
###  code snippet 4
 
```javascript
// A. Notasi kurung siku
{
  let buah = { nama: "Pisang", rasa: "manis" };
  console.log(buah["nama"] + " rasanya " + buah["rasa"]);
}
 
// B. Menjumlahkan stok
{
  let stok = { apel: 4, mangga: 6, pisang: 5 };
  let total = 0;
  for (let x in stok) {
    total += stok[x];
  }
  console.log(total);
}
 
// C. Jumlah isi
{
  let buah = { nama: "Duku", asal: "Palembang" };
  console.log(Object.values(buah).length);
}
 
// D. Nomor urut
{
  let warna = { apel: "merah", pisang: "kuning" };
  Object.entries(warna).forEach(([b, w], i) => {
    console.log(`${i + 1}. ${b} ${w}`);
  });
}
 
// E. Rapi dengan indentasi
{
  let buah = { nama: "Mangga", matang: true };
  console.log(JSON.stringify(buah, null, 2));
}
```
 
Output:
 
```text
Pisang rasanya manis
15
2
1. apel merah
2. pisang kuning
{
  "nama": "Mangga",
  "matang": true
}
```
 
###  code snippet 5
 
```javascript
// A. Objek bersarang
{
  let toko = { buah: { nama: "Melon", berat: 2 } };
  console.log(toko.buah.nama + " " + toko.buah.berat + " kg");
}
 
// B. Menghitung properti
{
  let buah = { nama: "Nanas", warna: "kuning", berat: 1 };
  let n = 0;
  for (let x in buah) {
    n++;
  }
  console.log(n);
}
 
// C. Cek isi
{
  let buah = { satu: "Kiwi", dua: "Lemon" };
  console.log(Object.values(buah).includes("Lemon"));
}
 
// D. Melihat pasangan
{
  let buah = { nama: "Jambu" };
  console.log(JSON.stringify(Object.entries(buah)));
}
 
// E. Memilih properti
{
  let buah = { nama: "Salak", harga: 7000, asal: "Bali" };
  console.log(JSON.stringify(buah, ["nama", "asal"]));
}
```
 
Output:
 
```text
Melon 2 kg
3
true
[["nama","Jambu"]]
{"nama":"Salak","asal":"Bali"}
```
 
## Security and Privacy
 
- **Data sensitif.** `JSON.stringify()` menyertakan semua properti biasa. Pilih properti yang aman dengan `replacer` agar kata sandi atau token tidak ikut tampil atau terkirim.
- **XSS.** Jangan memasukkan isi objek dari pengguna ke `innerHTML`. Gunakan `textContent`. `JSON.stringify()` tidak mengamankan teks untuk HTML.
- **Properti turunan.** `for...in` juga menelusuri properti dari *prototype*. Gunakan `Object.hasOwn()` jika hanya ingin properti milik objek.
- **Log produksi.** Hindari mencetak seluruh objek pengguna ke `console`.
 
## Technical Summary
 
- `Object.values()` dan `Object.entries()` hanya mengambil properti milik objek yang *enumerable* dan bernama string.
- `JSON.stringify()` mengabaikan properti bernilai `undefined`, fungsi, dan *symbol* pada objek.
- `JSON.stringify()` menghasilkan `TypeError` pada referensi melingkar (*circular reference*) dan nilai `BigInt`.
- Parameter `space` berupa angka dibatasi maksimal 10.
 
## Specifications
 
| Item | Keterangan |
|---|---|
| Bahasa | JavaScript (ECMAScript) |
| Standar | ECMA-262, ECMAScript 2026 (edisi ke-17) |
| Pengenalan fitur | `JSON.stringify()` sejak ES5; `Object.values()` dan `Object.entries()` sejak ES2017 |
| Format keluaran | Teks atau JSON |
| Ekstensi file | `.js`, `.mjs` |
 
## Compatibility
 
| Teknologi | Dukungan | Catatan |
|---|---|---|
| Browser modern (Chrome, Edge, Firefox, Safari) | Ya | Semua cara didukung |
| Internet Explorer 11 | Sebagian | Tidak mendukung `Object.values()` dan `Object.entries()` |
| Node.js | Ya | Versi 8 ke atas mendukung semua cara |
| Deno dan Bun | Ya | Untuk sisi server |
| TypeScript | Ya | Atur `lib` minimal `es2017` |
| JSON ke bahasa lain | Ya | Hasil JSON dapat dibaca Python, Java, PHP, dan lainnya |
 
## Reference
 
- Ecma International. (2026). *ECMAScript 2026 language specification* (ECMA-262, 17th ed.). https://tc39.es/ecma262
- Mozilla. (n.d.). *JSON.stringify()*. MDN Web Docs. https://developer.mozilla.org/Web/JavaScript/Reference/Global_Objects/JSON/stringify
- Mozilla. (n.d.). *Object.entries()*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries
