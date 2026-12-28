---
date: 2026-12-29T01:39:00+07:00
title: "JavaScript Iterations Code Challenge"
group: "JavaScript"
sorts: 83
terms: "programming"
owner: "Lulu Nafisha Lauda"
description: "A practical code challenge guide covering JavaScript Iterations, including for loops, while loops, for...of, forEach, and loop control statements."
---

## General

**JavaScript Iterations Code Challenge** merupakan kumpulan latihan yang membahas tentang **iterasi atau perulangan** dalam JavaScript. Dengan perulangan, suatu bagian kode bisa dijalankan berkali-kali, baik selama kondisi yang ditentukan masih terpenuhi maupun saat program sedang memproses elemen dalam struktur data seperti *Array* dan *String*.

## Attribute

Beberapa konsep perulangan yang dibahas dalam tantangan ini antara lain:

1. **Perulangan `for` dan `while`**

   Kedua jenis perulangan ini digunakan untuk menjalankan kode secara berulang. `for` biasanya dipakai ketika jumlah pengulangan atau indeks sudah dapat ditentukan, sedangkan `while` akan terus berjalan selama kondisinya bernilai `true`.

2. **Iterasi Koleksi (`for...of` dan `forEach`)**

   Kedua cara ini membantu mengambil atau memproses setiap elemen dalam *Array* maupun karakter dalam *String*, tanpa harus mengatur indeks satu per satu.

3. **Kontrol Perulangan (`break` dan `continue`)**

   `break` berfungsi untuk menghentikan perulangan, sedangkan `continue` digunakan ketika program ingin melewati proses pada satu putaran dan melanjutkan ke putaran berikutnya.

## Example

Berikut lima contoh tantangan kode (*code challenge*) yang menggunakan perulangan pada JavaScript, lengkap dengan hasilnya:

### Code Snippet 1

**Tantangan `for` Loop** — Perulangan ini digunakan untuk menampilkan proses pemeriksaan lantai oleh agen Daydream Inc. dari lantai pertama hingga ketiga.

```javascript
for (let floor = 1; floor <= 3; floor++) {
  console.log("Memeriksa lantai " + floor);
}
```

**Output:**

```text
Memeriksa lantai 1
Memeriksa lantai 2
Memeriksa lantai 3
```

### Code Snippet 2

**Tantangan `while` Loop** — Contoh berikut menggunakan `while` untuk menampilkan hitung mundur waktu sebelum anomali aktif. Perulangan berjalan selama nilai `timer` masih lebih besar dari nol.

```javascript
let timer = 3;

while (timer > 0) {
  console.log("Sisa waktu: " + timer);
  timer--;
}
```

**Output:**

```text
Sisa waktu: 3
Sisa waktu: 2
Sisa waktu: 1
```

### Code Snippet 3

**Tantangan `for...of` Loop** — Perulangan `for...of` digunakan untuk mengambil dan menampilkan setiap nama anggota Hyunmoo Team 1 dari dalam array.

```javascript
const squad = ["Agent Choi", "Agent Bronze", "Agent Grapes"];

for (let member of squad) {
  console.log(member);
}
```

**Output:**

```text
Agent Choi
Agent Bronze
Agent Grapes
```

### Code Snippet 4

**Tantangan `continue`** — Pada contoh ini, `continue` digunakan untuk melewati lantai ketiga. Meskipun satu lantai dilewati, perulangan tetap berjalan untuk memeriksa lantai lainnya.

```javascript
for (let floor = 1; floor <= 4; floor++) {
  if (floor === 3) {
    continue;
  }
  console.log("Lantai aman: " + floor);
}
```

**Output:**

```text
Lantai aman: 1
Lantai aman: 2
Lantai aman: 4
```

### Code Snippet 5

**Tantangan `forEach()`** — Metode `forEach()` digunakan untuk menjalankan fungsi pada setiap elemen array. Pada contoh ini, nama kode anomali ditampilkan bersama nomor urutnya.

```javascript
const codes = ["A-01", "B-02", "C-03"];

codes.forEach((code, index) => {
  console.log((index + 1) + ". Kode " + code);
});
```

**Output:**

```text
1. Kode A-01
2. Kode B-02
3. Kode C-03
```

## Security and Privacy

Saat membuat perulangan menggunakan `while` atau `for`, pastikan ada kondisi yang membuat perulangan berhenti. Jika tidak, program bisa mengalami *infinite loop* atau perulangan tanpa akhir. Kondisi ini dapat menggunakan sumber daya CPU dan memori secara berlebihan, bahkan membuat aplikasi atau browser tidak merespons.

## Technical Summary

JavaScript menggunakan mekanisme yang disebut *Iteration Protocol* untuk mengatur proses iterasi. Salah satu bagiannya adalah `Symbol.iterator`, yang digunakan oleh perulangan `for...of`. Objek yang dapat diiterasi (*iterable*), seperti `Array`, `String`, `Map`, dan `Set`, memiliki iterator yang memberikan hasil berupa `{ value, done }` pada setiap langkah. Proses iterasi akan selesai ketika nilai `done` menjadi `true`.

## Specifications

| Jenis Iterasi | Fungsi / Kegunaan |
| :--- | :--- |
| `for` | Menjalankan perulangan dengan pengaturan nilai awal, kondisi, dan perubahan counter. |
| `while` | Mengulang kode selama kondisi yang diberikan bernilai `true`. |
| `for...of` | Mengambil nilai dari setiap elemen objek *iterable*, seperti Array dan String. |
| `forEach()` | Menjalankan fungsi callback untuk setiap elemen dalam array. |
| `break` / `continue` | `break` menghentikan perulangan, sedangkan `continue` melewati satu putaran. |

## Compatibility

| Fitur | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `for`, `while`, `break`, `continue` | Didukung | Didukung | Didukung | Didukung | Didukung |
| `forEach()` (ES5) | Didukung | Didukung | Didukung | Didukung | Didukung |
| `for...of` (ES6) | Didukung (38+) | Didukung (12+) | Didukung (13+) | Didukung (7+) | Didukung (0.12+) |

## Reference

- W3Schools. (n.d.). *JavaScript Loops*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_loop_for.asp
- MDN Web Docs. (n.d.). *Loops and iteration*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration
