---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Control Flow"
group: "javascript"
sorts: 108
terms: "programing"
owner: "nayla-farah-nursetyowati" 
description: "Penjelasan dan contoh alur kontrol pada JavaScript"
---

## General

*Control flow* adalah urutan eksekusi pernyataan dalam program. Secara bawaan JavaScript berjalan dari atas ke bawah. Urutan itu bisa diubah dengan kondisi, perulangan, pernyataan lompatan, dan pemanggilan fungsi.

## Attribute

| Kelompok | Sintaks | Fungsi |
|---|---|---|
| Kondisi | `if`, `if...else`, `switch`, `? :` | Memilih cabang |
| Perulangan | `for`, `while`, `do...while` | Mengulang kode |
| Lompatan | `break`, `continue`, `return`, `throw` | Mengalihkan alur |
| Fungsi | `function` | Kode yang dijalankan saat dipanggil |

## Example

Semua contoh dijalankan dengan Node.js v22.24.0.

### code snippet 1

**Alur bawaan (berurutan)**

 secara bawaan, JavaScript menjalankan kode dari atas ke bawah. Baris `z` bisa dihitung karena `x` dan `y` sudah ada lebih dulu.

```javascript
let x = 5;
let y = 6;
let z = x + y;
console.log(z);
```

Output:

```text
11
```

### code snippet 2

**Alur bercabang: `if...else`, ternary, dan `switch`**

 kondisi membuat program mengambil keputusan dan memilih cabang yang dijalankan.

```javascript
const age = 20;

if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}

console.log(age >= 17 ? "Boleh buat KTP" : "Belum boleh");

const hari = 2;
switch (hari) {
  case 1:
    console.log("Senin");
    break;
  case 2:
    console.log("Selasa");
    break;
  default:
    console.log("Hari lain");
}
```

Output:

```text
Adult
Boleh buat KTP
Selasa
```

### code snippet 3

**Perulangan: `for`, `while`, `do...while`**

 loop menjalankan kode berkali-kali selama syarat masih benar. `do...while` selalu berjalan minimal satu kali.

```javascript
for (let i = 0; i < 3; i++) {
  console.log("for", i);
}

let j = 0;
while (j < 2) {
  console.log("while", j);
  j++;
}

let k = 10;
do {
  console.log("do...while", k);
} while (k < 5);
```

Output:

```text
for 0
for 1
for 2
while 0
while 1
do...while 10
```

### code snippet 4

**Pernyataan lompatan: `break`, `continue`, `return`, `throw`**

perintah ini mengubah alur secara langsung: `break` keluar dari loop atau switch, `continue` melewati satu putaran, `return` keluar dari fungsi, dan `throw` melempar error ke penanganan error.

```javascript
for (let i = 0; i < 10; i++) {
  if (i === 1) continue;
  if (i === 3) break;
  console.log("i =", i);
}

function bagi(a, b) {
  if (b === 0) throw new Error("Tidak bisa dibagi nol");
  return a / b;
}

try {
  console.log(bagi(10, 2));
  console.log(bagi(10, 0));
} catch (err) {
  console.log("Error:", err.message);
}
```

Output:

```text
i = 0
i = 2
5
Error: Tidak bisa dibagi nol
```

### code snippet 5

**Alur fungsi**

 fungsi adalah blok kode yang dapat digunakan ulang dan baru berjalan ketika dipanggil.

```javascript
function myFunction(p1, p2) {
  console.log("Fungsi dijalankan");
  return p1 * p2;
}

console.log("Sebelum dipanggil");
const hasil = myFunction(4, 3);
console.log("Hasil:", hasil);
```

Output:

```text
Sebelum dipanggil
Fungsi dijalankan
Hasil: 12
```

###  code snipet 6

**JavaScript bersifat *single-threaded***

JavaScript mengerjakan satu hal pada satu waktu. Kode asinkron seperti `setTimeout` menunggu sampai kode yang sedang berjalan selesai.

```javascript
console.log("Mulai");

setTimeout(() => console.log("Dari timer"), 0);

let total = 0;
for (let i = 1; i <= 1000000; i++) total += i;
console.log("Total:", total);

console.log("Selesai");
```

Output:

```text
Mulai
Total: 500000500000
Selesai
Dari timer
```

## Security and Privacy

- Loop tanpa akhir atau perhitungan berat dapat membekukan halaman atau server karena hanya ada satu thread utama.
- Batasi jumlah perulangan yang ditentukan oleh input pengguna.
- Pemeriksaan hak akses di browser bisa diubah pengguna, sehingga harus diulang di server.
- Jangan menampilkan detail error atau data pribadi kepada pengguna.

## Technical Summary

- `switch` membandingkan dengan kesetaraan ketat (`===`).
- Tanpa `break`, eksekusi `switch` berlanjut ke `case` berikutnya.
- Callback `setTimeout` berjalan setelah *call stack* kosong, meskipun jedanya 0 ms.
- Pemrograman asinkron membantu saat menunggu I/O, tetapi tidak membuat perhitungan berat berjalan paralel. Untuk itu gunakan Web Worker atau worker thread.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript (ECMAScript) |
| Topik | *Control flow* |
| Model eksekusi | Satu thread per *agent*, dengan *event loop* |
| Lingkungan uji | Node.js v22.24.0 |

## Compability

| Fitur | JavaScript | Python | Java | Rust |
|---|---|---|---|---|
| `if...else` | Ya | Ya | Ya | Ya |
| Pilihan banyak cabang | `switch` | `match` (3.10+) | `switch` | `match` |
| Ternary `? :` | Ya | `a if c else b` | Ya | `if` sebagai ekspresi |
| `do...while` | Ya | Tidak ada | Ya | Tidak ada |
| `throw` | Ya | `raise` | Ya | `Result` dan `panic!` |

## Reference

- MDN Web Docs. (n.d.). *Control flow and error handling*. https://developer.mozilla.org/en-US/docs/JavaScript/Guide/Statements
- MDN Web Docs. (n.d.). *JavaScript execution model*. https://developer.mozilla.org/docs/Web/JavaScript/Reference/Execution_model
- W3Schools. (n.d.). *JavaScript control flow*. https://www.w3schools.com/js/js_control_flow.asp
