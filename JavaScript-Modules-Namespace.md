---
date: 2026-12-27T01:35:00+07:00
title: "JS Module Namespace"
group: "javascript"
sorts: 256
terms: "programming"
owner: Aylaffaiqa
description: "Terjemahan materi JS Module Namespace beserta contoh penerapan kode dan output-nya."
---

## General

**JS Module Namespace** membahas penggunaan sintaks `import * as name from "module"` pada ES Modules untuk menghasilkan *module namespace object* yang bersifat *read-only*, tanpa prototipe (`null`), memiliki *live binding*, serta mendukung *re-export* dan *aggregator script*.

## Attribute

- **Judul Halaman:** JS Module Namespace
- **Bahasa Pemrograman:** JavaScript (ES Modules)
- **Topik Utama:** `import * as`, *live binding*, *null prototype*, `export * from`, `export * as`, *aggregator script*
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Mengimpor seluruh ekspor modul ke dalam *module namespace object*:

```javascript
// math_module.js
export const PI = 3.14159;
export function add(a, b) {
  return a + b;
}
export function multiply(a, b) {
  return a * b;
}

// main.js
import * as math from "./math_module.js";
console.log(math.add(4, 6), math.multiply(3, 5));
```

**Output**

```text
10 15
```

### code snipet 2

Mengecek prototipe `null` dan daftar kunci *enumerable* pada *namespace object*:

```javascript
import * as math from "./math_module.js";
console.log(Object.getPrototypeOf(math) === null, Object.keys(math));
```

**Output**

```text
true [ 'PI', 'add', 'multiply' ]
```

### code snipet 3

Memperlihatkan *live binding* ketika nilai ekspor di dalam modul berubah:

```javascript
// counter.js
export let count = 1;
export function increment() {
  count += 1;
}

// app.js
import * as counter from "./counter.js";
counter.increment();
console.log(counter.count);
```

**Output**

```text
2
```

### code snipet 4

Mengekspor ulang seluruh *named export* melalui *aggregator script* (`export * from`):

```javascript
// utilities.js
export * from "./math_module.js";

// consumer.js
import * as utils from "./utilities.js";
console.log(utils.PI.toFixed(2));
```

**Output**

```text
3.14
```

### code snipet 5

Mengelompokkan ekspor ulang ke dalam satu *namespace* dengan `export * as`:

```javascript
// index.js
export * as math from "./math_module.js";

// usage.js
import { math } from "./index.js";
console.log(math.add(12, 8));
```

**Output**

```text
20
```

## Security and Privacy

*Module namespace object* bersifat *read-only* terhadap penugasan ulang langsung, tetapi *aggregator script* yang menggunakan `export * from` dapat secara tidak sengaja mengekspos simbol internal atau *named export* baru dari modul turunan. Audit ekspor publik dan batasi jalur impor hanya ke modul yang tepercaya.

## Technical Summary

*Module namespace object* merupakan objek eksotis ECMAScript tanpa prototipe (`[[Prototype]] = null`) yang memetakan *named export* ke *binding* modul aslinya. Perubahan nilai *export* di modul sumber langsung terlihat melalui objek *namespace* tanpa penyalinan nilai.

## Spesifications

* **Impor Namespace:** `import * as <name> from "<module>"`
* **Re-export:** `export * from "<module>"`, `export * as <name> from "<module>"`, `export { <name> } from "<module>"`
* **Karakteristik Objek:** *Immutable/read-only binding*, *enumerable*, prototipe `null`

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Browser Modern (Chrome, Firefox, Safari, Edge) | Penuh | `import * as` dan `export *` sejak ES2015; `export * as` sejak ES2020 |
| Node.js, Deno & Bun | Penuh | Mendukung ES Modules dan *re-export* lintas berkas |
| *Bundler* (Vite, Rollup, Webpack, esbuild) | Penuh | Mendukung *tree-shaking* dan *namespace resolution* |

## Reference

* Ecma International. (2024). *ECMAScript Language Specification: Module Namespace Objects*. https://tc39.es/ecma262/
* MDN Web Docs. (2025). *import*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import
* W3Schools. (2025). *JavaScript modules*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_modules.asp
