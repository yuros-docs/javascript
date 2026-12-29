---
date: 2026-12-26T09:25:00+07:00
title: "JavaScript Reserved Words (Keywords)"
group: "JavaScript"
sorts: 132
terms: "programming"
owner: Rio Surya Saputra
description: "Kata yang dicadangkan di JavaScript"
---

## General
Keyword atau *reserved word* adalah kata yang sudah memiliki arti khusus di JavaScript, sehingga tidak boleh dipakai sebagai nama variabel, fungsi, atau label.

- Contoh: `break`, `case`, `class`, `const`, `continue`, `default`, `delete`, `else`, `export`, `for`, `function`, `if`, `import`, `new`, `return`, `switch`, `this`, `typeof`, `var`, `while`.
- Sebagian kata hanya dicadangkan pada *strict mode*, misalnya `interface`, `private`, `public`, `static`.
- Hindari juga memakai nama objek bawaan seperti `Array`, `Date`, atau `Math`.

## Attribute
- Keyword kontrol alur
- Keyword deklarasi
- Kata khusus strict mode
- Nama bawaan yang sebaiknya dihindari

## Example
### code snipet 1: const dan let

```javascript
const kampus = "UIN Jakarta";
let semester = 3;
console.log(kampus, semester);
```

**Output:**

```text
UIN Jakarta 3
```

### code snipet 2: function dan return

```javascript
function kuadrat(n) { return n * n; }
console.log(kuadrat(6));
```

**Output:**

```text
36
```

### code snipet 3: for, continue, dan break

```javascript
for (let i = 1; i <= 6; i++) {
  if (i === 2) continue;
  if (i === 5) break;
  console.log(i);
}
```

**Output:**

```text
1
3
4
```

### code snipet 4: typeof

```javascript
console.log(typeof "teks");
console.log(typeof 10);
console.log(typeof true);
```

**Output:**

```text
string
number
boolean
```

### code snipet 5: Kesalahan jika keyword jadi nama variabel

```javascript
try {
  new Function("let class = 5;");
} catch (e) {
  console.log(e.name + ": " + e.message);
}
```

**Output:**

```text
SyntaxError: Unexpected token 'class'
```

## Security and Privacy
Tidak berdampak langsung pada privasi. Hindari menimpa nama bawaan agar perilaku kode tidak berubah.

## Technical Summary
Pemakaian keyword sebagai nama variabel menghasilkan SyntaxError.

## Spesifications
Diatur dalam standar ECMAScript.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Java | punya daftar keyword sendiri |
| Python | punya daftar keyword sendiri |
| PHP | nama variabel diawali $ |
| TypeScript | mengikuti JavaScript ditambah kata khusus |

## Reference
- W3Schools. (2026). *JavaScript Reserved Words (Keywords)*. https://www.w3schools.com/js/js_reserved.asp
