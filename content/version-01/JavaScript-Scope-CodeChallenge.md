---
date: 2026-12-29T01:24:00+07:00
title: "JavaScript Scope Code Challenge"
group: "JavaScript"
sorts: 147
terms: "programming"
owner: "Lulu Nafhisa Lauda"
description: "A practical code challenge guide covering JavaScript Scope rules, including global scope, function scope, and block scope with let, const, and var."
---

## General

**JavaScript Scope Code Challenge** berisi latihan dan tantangan pemrograman untuk memahami konsep **ruang lingkup (*scope*)** pada JavaScript. Scope mengatur bagian mana dalam program yang dapat mengakses suatu variabel, fungsi, atau objek.

## Attribute

Ada beberapa konsep Scope yang menjadi fokus dalam tantangan ini:

1. **Global Scope**

   Variabel yang dibuat di luar fungsi maupun blok dapat diakses dari berbagai bagian program.

2. **Function Scope (Local Scope)**

   Variabel yang dideklarasikan di dalam fungsi, baik menggunakan `var`, `let`, maupun `const`, hanya bisa digunakan dari dalam fungsi tersebut.

3. **Block Scope**

   Variabel yang menggunakan `let` atau `const` dan dibuat di dalam blok `{ ... }`, misalnya pada `if` atau `for`, hanya berlaku di dalam blok itu. Berbeda dengan keduanya, `var` tidak dibatasi oleh *block scope*.

## Example

Berikut lima contoh tantangan kode mengenai Scope pada JavaScript beserta hasil dari masing-masing kode:

### Code Snippet 1

**Tantangan Global Scope** — Contoh ini menunjukkan bahwa variabel yang berada di luar fungsi tetap bisa dipanggil dari dalam fungsi.

```javascript
let company = "Daydream Inc.";

function showCompany() {
  console.log(company);
}

showCompany();
```

**Output:**

```text
Daydream Inc.
```

### Code Snippet 2

**Tantangan Function Scope** — Variabel lokal dapat menggunakan nama yang sama dengan variabel global. Kondisi ini disebut *variable shadowing*, dan nilai variabel global tetap tidak berubah.

```javascript
let agent = "Kim Soleum";

function assignMission() {
  let agent = "Agent Grapes";
  console.log(agent);
}

assignMission();
console.log(agent);
```

**Output:**

```text
Agent Grapes
Kim Soleum
```

### Code Snippet 3

**Tantangan Block Scope** — Contoh ini memperlihatkan bahwa variabel `let` yang dibuat di dalam blok `if` hanya berlaku di dalam blok tersebut. Variabel di luar blok tetap memiliki nilainya sendiri.

```javascript
let status = "Aman";

if (true) {
  let status = "Waspada Anomali";
  console.log(status);
}

console.log(status);
```

**Output:**

```text
Waspada Anomali
Aman
```

### Code Snippet 4

**Tantangan `var` di dalam Blok** — Berbeda dari `let` dan `const`, variabel `var` tidak dibatasi oleh *block scope*. Karena itu, deklarasi `var` di dalam blok `if` dapat memengaruhi nilai yang terlihat setelah blok selesai dijalankan.

```javascript
var team = "Hyunmoo Team 1";

if (true) {
  var team = "Hyunmoo Team 3";
}

console.log(team);
```

**Output:**

```text
Hyunmoo Team 3
```

### Code Snippet 5

**Tantangan Nested Function Scope** — Fungsi yang berada di dalam fungsi lain (*inner function*) dapat menggunakan variabel yang dideklarasikan pada fungsi luarnya (*outer function*).

```javascript
function startMission() {
  let leader = "Agent Haegeum";

  function report() {
    console.log("Laporan dikirim ke " + leader);
  }

  report();
}

startMission();
```

**Output:**

```text
Laporan dikirim ke Agent Haegeum
```

## Security and Privacy

Terlalu banyak menggunakan variabel dengan *global scope* bisa menimbulkan masalah, salah satunya *naming collision* atau bentrokan nama variabel. Selain itu, bagian kode lain, termasuk skrip dari pihak ketiga, berpotensi mengubah data yang seharusnya tetap terjaga. Untuk mengurangi risiko tersebut, gunakan `let` atau `const` di dalam fungsi maupun blok lokal jika variabel memang hanya diperlukan di bagian tersebut.

## Technical Summary

JavaScript mengatur jangkauan variabel dengan konsep *Lexical Scoping*. Ketika sebuah variabel dipanggil, JavaScript akan mencari deklarasinya terlebih dahulu pada scope tempat kode tersebut dijalankan. Jika variabel tidak ditemukan, pencarian dilanjutkan ke scope di luarnya atau scope induk, sampai ditemukan atau mencapai *global scope*.

## Specifications

| Keyword | Global Scope | Function Scope | Block Scope |
| :--- | :--- | :--- | :--- |
| `var` | Ya | Ya | Tidak |
| `let` | Ya | Ya | Ya |
| `const` | Ya | Ya | Ya |

## Compatibility

| Fitur | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Global & Function Scope (`var`) | Didukung | Didukung | Didukung | Didukung | Didukung |
| Block Scope (`let`, `const` - ES6) | Didukung (49+) | Didukung (12+) | Didukung (44+) | Didukung (10+) | Didukung (6.0+) |

## Reference

- W3Schools. (n.d.). *JavaScript Scope*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_scope.asp
- MDN Web Docs. (n.d.). *Scope*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Glossary/Scope
