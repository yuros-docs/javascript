---
date: 2026-12-25T18:00:00+07:00
title: "JavaScript Assignment"
group: "JavaScript"
sorts: 121
terms: "programming"
owner: Rio Surya Saputra
description: "Operator penugasan JavaScript"
---

## General
Operator penugasan memberikan nilai ke variabel. Yang paling dasar adalah `=`. Operator gabungan melakukan operasi sekaligus menyimpan hasilnya.

| Operator | Sama dengan |
|---|---|
| `x += y` | `x = x + y` |
| `x -= y` | `x = x - y` |
| `x *= y`, `x /= y`, `x %= y` | kali, bagi, sisa bagi |
| `x **= y` | `x = x ** y` (pangkat) |

Selain itu ada operator geser bit (`<<=`, `>>=`, `>>>=`), bitwise (`&=`, `|=`, `^=`), dan logika (`&&=`, `||=`, `??=`).

## Attribute
- `=` : penugasan
- `+=` `-=` `*=` `/=` `%=` `**=` : aritmetika
- `&&=` `||=` `??=` : logika

## Example
### code snipet 1: Tambah dan kurang

```javascript
let saldo = 100;
saldo += 50;
saldo -= 30;
console.log(saldo);
```

**Output:**

```text
120
```

### code snipet 2: Kali, bagi, sisa, pangkat

```javascript
let x = 10;
x *= 3; console.log(x);
x /= 5; console.log(x);
x %= 4; console.log(x);
x **= 3; console.log(x);
```

**Output:**

```text
30
6
2
8
```

### code snipet 3: Menggabungkan teks

```javascript
let salam = "Halo";
salam += ", dunia!";
console.log(salam);
```

**Output:**

```text
Halo, dunia!
```

### code snipet 4: Operator logika ||= dan &&=

```javascript
let nama = "";
nama ||= "Tamu";
let aktif = true;
aktif &&= "sedang login";
console.log(nama);
console.log(aktif);
```

**Output:**

```text
Tamu
sedang login
```

### code snipet 5: Nullish coalescing ??=

```javascript
let diskon = 0;
let ongkir;
diskon ??= 10;
ongkir ??= 9000;
console.log(diskon, ongkir);
```

**Output:**

```text
0 9000
```

## Security and Privacy
Perhatikan konversi tipe otomatis, misalnya `+=` pada teks dari form akan menyambung teks, bukan menjumlahkan.

## Technical Summary
Operator logika gabungan hanya mengisi nilai jika syaratnya terpenuhi.

## Spesifications
Standar ECMAScript; `&&=`, `||=`, dan `??=` sejak ES2021.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Java | operator gabungan aritmetika |
| Python | += dan sejenisnya |
| PHP | termasuk ??= |
| C | operator gabungan aritmetika dan bit |

## Reference
- W3Schools. (2026). *JavaScript Assignment*. https://www.w3schools.com/js/js_assignment.asp
