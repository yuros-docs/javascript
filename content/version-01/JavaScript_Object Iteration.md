---
date: 2026-12-26T12:40:00+07:00
title: "JavaScript Object Iterations"
group: "JavaScript"
sorts: 278
terms: "programing"
owner: Rio Surya Saputra
description: "Menelusuri properti objek"
---

## General
Iterasi objek berarti menelusuri properti objek satu per satu.

- `for...in` menelusuri nama properti (key).
- `Object.keys()` menghasilkan array key, `Object.values()` array nilai, dan `Object.entries()` array pasangan `[key, nilai]`.
- `forEach()` atau `for...of` dapat dipakai pada array hasil tersebut.
- `JSON.stringify()` mengubah objek menjadi teks sehingga seluruh isinya mudah dilihat.

## Attribute
- `for...in`
- `Object.keys()`, `values()`, `entries()`
- `JSON.stringify()`

## Example
### code snipet 1: for...in

```javascript
const mhs = { nama: "Rio", kelas: "3A" };
for (const k in mhs) console.log(k + " = " + mhs[k]);
```

**Output:**

```text
nama = Rio
kelas = 3A
```

### code snipet 2: Object.keys()

```javascript
const buku = { judul: "Bumi", penulis: "Tere Liye", tahun: 2014 };
console.log(Object.keys(buku));
```

**Output:**

```text
[ 'judul', 'penulis', 'tahun' ]
```

### code snipet 3: Object.values()

```javascript
const nilai = { uts: 80, uas: 90 };
let total = 0;
for (const n of Object.values(nilai)) total += n;
console.log("Total:", total);
```

**Output:**

```text
Total: 170
```

### code snipet 4: Object.entries()

```javascript
const stok = { pulpen: 10, buku: 4 };
for (const [barang, jml] of Object.entries(stok)) console.log(`${barang}: ${jml}`);
```

**Output:**

```text
pulpen: 10
buku: 4
```

### code snipet 5: JSON.stringify()

```javascript
console.log(JSON.stringify({ kota: "Jakarta", aktif: true }));
```

**Output:**

```text
{"kota":"Jakarta","aktif":true}
```

## Security and Privacy
Saring data sensitif sebelum objek diubah menjadi JSON atau dicetak.

## Technical Summary
`for...in` juga menelusuri properti turunan yang enumerable, sedangkan `Object.keys()` tidak.

## Spesifications
`Object.entries()` dan `values()` sejak ES2017.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Python | dict.items() |
| PHP | foreach pada array |
| Java | Map.entrySet() |
| Kotlin | perulangan pada Map |

## Reference
- W3Schools. (2026). *JavaScript Object Iterations*. https://www.w3schools.com/js/js_object_iterations.asp
