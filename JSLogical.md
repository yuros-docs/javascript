---
date: 2026-12-28T12:30:00+07:00
title: "JavaScript Logical Operators"
group: "JavaScript"
sorts: 1
terms: "programing"
owner: Sinta Nurjannah
description: "Panduan mengenai operator logika di JavaScript (AND &&, OR ||, dan NOT !) untuk menggabungkan atau membalikkan kondisi boolean."
---

## General
Operator logika (*logical operators*) di JavaScript digunakan untuk menentukan logika di antara variabel atau nilai. Operator ini sangat sering dipakai bersama pernyataan `if` untuk menggabungkan dua atau lebih kondisi sekaligus, misalnya mengecek apakah seseorang sudah login **dan** memiliki akses admin, atau mengecek apakah suatu hari adalah Sabtu **atau** Minggu.

## Attribute
- AND (`&&`): Menghasilkan `true` **hanya jika semua** kondisi bernilai `true`. Jika ada satu saja yang `false`, hasilnya `false`.
- OR (`||`): Menghasilkan `true` jika **minimal ada satu** kondisi yang bernilai `true`. Hanya akan `false` jika semuanya `false`.
- NOT (`!`): Membalikkan nilai boolean. Nilai `true` berubah menjadi `false`, dan nilai `false` berubah menjadi `true`.

## Example
Berikut adalah lima contoh penerapan operator logika dalam kasus sederhana beserta outputnya.

### Contoh 1
Operator AND (`&&`) — Keduanya Harus Benar
```javascript
let punyaSim = true;
let umurCukup = true;
let bolehMenyetir = punyaSim && umurCukup;
console.log(bolehMenyetir);
Output:
text
true
```

### Contoh 2
Operator AND (&&) — Salah Satu Salah
```JavaScript
let nilaiUjian = 85;
let absensi = 60;
let lulus = (nilaiUjian >= 75) && (absensi >= 80);
console.log(lulus);
Output:
text
false
```

### Contoh 3
Operator OR (||) — Salah Satu Benar
```JavaScript
let hari = "Minggu";
let libur = (hari === "Sabtu") || (hari === "Minggu");
console.log(libur);
Output:
text
true
```

### Contoh 4
Operator NOT (!) — Membalikkan Nilai
```JavaScript
let sedangHujan = false;
let bisaJalanJalan = !sedangHujan;
console.log(bisaJalanJalan);
Output:
text
true
```

### Contoh 5
Memberikan Nilai Default dengan OR (||)
```JavaScript
let namaInput = "";
let namaTampil = namaInput || "Tamu";
console.log(namaTampil);
Output:
text
Tamu
```

### Security and Privacy
- Hati-hati dengan Short-Circuiting: Saat menggunakan operator || untuk nilai default, pastikan data sensitif atau nilai sah seperti 0 atau false tidak tertimpa secara tidak sengaja (gunakan operator Nullish Coalescing ?? jika hanya ingin mengecek null atau undefined).
- Validasi Akses: Saat menggabungkan banyak syarat keamanan dengan && dan ||, selalu gunakan tanda kurung () untuk mengelompokkan kondisi dengan jelas agar tidak terjadi kesalahan prioritas eksekusi (operator precedence).

### Technical Summary
Operator && dan || di JavaScript bekerja dengan sistem short-circuit evaluation:
- Pada A && B, jika A bernilai false, JavaScript langsung berhenti dan mengembalikan nilai A tanpa mengecek B.
- Pada A || B, jika A bernilai true, JavaScript langsung berhenti dan mengembalikan nilai A tanpa mengecek B.
Menariknya, di JavaScript kedua operator ini sebenarnya mengembalikan nilai operand asli yang terakhir dievaluasi, bukan selalu dipaksa menjadi true/false.

## Spesifications
- Standar: ECMAScript (ES1 dan versi setelahnya).
- Prioritas Eksekusi (Precedence): ! (paling tinggi) → && (menengah) → || (paling rendah).
- Associativity: Left-to-right untuk && dan ||; Right-to-left untuk !.

## Compability
| Teknologi / Browser | Dukungan Minimum | Keterangan |
| --- | --- | --- |
| Google Chrome	| Versi 1 |	Didukung penuh |
| Mozilla Firefox | Versi 1	| Didukung penuh |
| Safari | Versi 1	| Didukung penuh |
| Microsoft Edge | Versi 12	| Didukung penuh |
| Node.js | Versi 0.1.0	| Didukung penuh |

## Reference
W3Schools. (n.d.). *JavaScript Comparison and Logical Operators*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/js/js_logical.asp