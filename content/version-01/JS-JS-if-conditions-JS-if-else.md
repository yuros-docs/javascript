---
date: 2026-12-24T09:00:00+07:00
title: "JavaScript else Statement"
group: "JavaScript"
sorts: 78
terms: "programing"
owner: Insan Muliananda Hafiizh
description: "Guide to JavaScript else and else if conditional statements for executing code blocks based on evaluated conditions."
---

# JavaScript If Else

## General
Dalam bahasa pemrograman JavaScript, pernyataan `else` digunakan untuk menjalankan blok kode tertentu apabila kondisi pada `if` bernilai salah (`false`). Apabila terdapat beberapa kondisi yang perlu diperiksa secara berurutan, pernyataan `else if` digunakan untuk menguji kondisi berikutnya jika kondisi sebelumnya tidak terpenuhi.

## Attributes
| Kata Kunci / Fungsi | Pengertian |
|---|---|
| `else` | Menjalankan blok kode apabila kondisi pada `if` atau `else if` bernilai `false` |
| `else if` | Menguji kondisi baru apabila kondisi sebelumnya bernilai `false` |
| `Math.random()` | Menghasilkan angka desimal acak dalam rentang `0` hingga kurang dari `1` |
| `document.getElementById()` | Mengambil elemen HTML berdasarkan nilai atribut `id` |
| `.innerHTML` | Mengatur atau mengubah konten HTML di dalam suatu elemen |

## Examples

### The else Statement
Gunakan pernyataan `else` untuk menentukan blok kode yang dijalankan apabila kondisi pada `if` bernilai `false`.

#### Contoh asli
```javascript
if (hour < 18) {
  greeting = "Good day";
} else {
  greeting = "Good evening";
}
```

#### 5 contoh tambahan
**1.**
```javascript
if (nilai >= 75) {
  status = "Lulus";
} else {
  status = "Remedial";
}
```

**2.**
```javascript
if (stok > 0) {
  pesan = "Barang tersedia";
} else {
  pesan = "Stok habis";
}
```

**3.**
```javascript
if (suhu > 30) {
  cuaca = "Panas";
} else {
  cuaca = "Normal";
}
```

**4.**
```javascript
if (umur >= 17) {
  izin = "Boleh ikut";
} else {
  izin = "Belum cukup umur";
}
```

**5.**
```javascript
if (saldo >= harga) {
  hasil = "Bisa dibayar";
} else {
  hasil = "Saldo kurang";
}
```

### The else if Statement
Gunakan pernyataan `else if` untuk menentukan kondisi baru apabila kondisi pertama bernilai `false`.

#### Contoh asli
```javascript
if (time < 10) {
  greeting = "Good morning";
} else if (time < 20) {
  greeting = "Good day";
} else {
  greeting = "Good evening";
}
```

#### 5 contoh tambahan
**1.**

```javascript
if (nilai >= 90) {
  grade = "A";
} else if (nilai >= 80) {
  grade = "B";
} else {
  grade = "C";
}
```

**2.**
```javascript
if (jam < 12) {
  salam = "Selamat pagi";
} else if (jam < 18) {
  salam = "Selamat sore";
} else {
  salam = "Selamat malam";
}
```

**3.**
```javascript
if (angka > 0) {
  jenis = "Positif";
} else if (angka < 0) {
  jenis = "Negatif";
} else {
  jenis = "Nol";
}
```

**4.**
```javascript
if (kecepatan > 80) {
  info = "Terlalu cepat";
} else if (kecepatan >= 40) {
  info = "Kecepatan pas";
} else {
  info = "Terlalu pelan";
}
```

**5.**
```javascript
if (lampu == "merah") {
  aksi = "Berhenti";
} else if (lampu == "kuning") {
  aksi = "Hati-hati";
} else {
  aksi = "Jalan";
}
```

### Pemilihan Acak dengan Math.random()
Contoh berikut memilih salah satu keluaran secara acak dengan peluang sekitar 50 persen, lalu menampilkannya ke dalam elemen HTML.

#### Contoh asli
```javascript
let text;
if (Math.random() < 0.5) {
  text = "<a href='[https://w3schools.com](https://w3schools.com)'>Visit W3Schools</a>";
} else {
  text = "<a href='[https://wwf.org](https://wwf.org)'>Visit WWF</a>";
}
document.getElementById("demo").innerHTML = text;
```

#### 5 contoh tambahan
**1.**
```javascript
let hasil;
if (Math.random() < 0.5) {
  hasil = "Giliran pemain 1";
} else {
  hasil = "Giliran pemain 2";
}
document.getElementById("demo").innerHTML = hasil;
```

**2.**
```javascript
let tebakan;
if (Math.random() < 0.5) {
  tebakan = "Gambar";
} else {
  tebakan = "Angka";
}
document.getElementById("demo").innerHTML = tebakan;
```

**3.**
```javascript
let menu;
if (Math.random() < 0.5) {
  menu = "Nasi goreng";
} else {
  menu = "Mie goreng";
}
document.getElementById("demo").innerHTML = menu;
```

**4.**
```javascript
let sapaan;
if (Math.random() < 0.5) {
  sapaan = "Halo teman!";
} else {
  sapaan = "Hai semuanya!";
}
document.getElementById("demo").innerHTML = sapaan;
```

**5.**
```javascript
let warna;
if (Math.random() < 0.5) {
  warna = "Merah";
} else {
  warna = "Biru";
}
document.getElementById("demo").innerHTML = warna;
```

## Security and Privacy
Tidak terdapat dampak langsung terhadap keamanan atau privasi pada contoh dasar ini. Namun, pengisian konten menggunakan `.innerHTML` sebaiknya tidak memuat masukan pengguna yang belum disanitasi agar terhindar dari risiko *Cross-Site Scripting* (XSS), serta `Math.random()` tidak semestinya digunakan untuk kebutuhan keamanan atau kriptografi.

## Technical Summary
Evaluasi kondisi dilakukan secara berurutan dari atas ke bawah. Ketika satu kondisi bernilai `true`, hanya blok kode pada kondisi tersebut yang dijalankan, sedangkan cabang berikutnya dilewati.

## Specifications
Merupakan bagian dari struktur kontrol percabangan standar (`if ... else if ... else`) pada bahasa pemrograman JavaScript.

## Compatibility
Didukung oleh seluruh peramban web modern dan berbagai versi standar JavaScript.

## References
W3Schools JavaScript else Statement: https://www.w3schools.com/js/js_if_else.asp