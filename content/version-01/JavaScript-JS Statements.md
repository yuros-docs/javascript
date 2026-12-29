---
date: 2026-12-27T15:10:00+07:00
title: "JS Statements"
group: "JS Reference"
sorts: 135
terms: "programing"
owner: Azmia El Fakhira Averus
description: “A comprehensive reference to JavaScript statements (statement identifiers, variable and function declarations, flow control, loops, modules, and error handling) based on W3Schools.”
---

## General
JavaScript statements diawali oleh **statement identifier** (kata kunci tercadang yang tidak boleh dipakai sebagai nama variabel) untuk menentukan aksi yang dijalankan oleh mesin JavaScript. Referensi lengkap pada materi ini mencakup blok pernyataan (`{}`), deklarasi (`const`, `let`, `var`, `class`, `function`, `async function`, `function*`, `async function*`), kontrol alur dan perulangan (`if...else...else if`, `switch`, `for`, `for...in`, `for...of`, `for await...of`, `while`, `do...while`, `break`, `continue`, `return`), impor modul (`import`, `import attributes`), penanganan error (`try...catch...finally`, `throw`), *debugging* (`debugger`), serta deklarasi *resource disposal* (`using`, `await using`).

## Attribute
| Atribut / Elemen | Deskripsi |
| :--- | :--- |
| **`const` / `let` / `var`** | Deklarasi variabel (konstanta, *block-scoped*, atau *function-scoped*) |
| **`if...else...else if` / `switch`** | Percabangan eksekusi berdasarkan kondisi atau kasus |
| **`for` / `for...in` / `for...of` / `while`** | Struktur perulangan blok kode, properti objek, atau nilai *iterable* |
| **`try...catch...finally` / `throw`** | Blok penanganan error dan pelemparan eksepsi |
| **`import` / `import attributes`** | Impor modul baca-saja dan aturan pemuatan modul |
| **`using` / `await using`** | Deklarasi variabel lokal yang dilepas secara sinkron atau asinkron |

## Example

### code snipet 1
```javascript
{
  const pajak = 0.11;
  let subtotal = 120000;
  console.log(subtotal + subtotal * pajak);
}
```

### code snipet 2
```javascript
const daftarMenu = ["Kopi Hitam", "Matcha", "Latte"];
for (const item of daftarMenu) {
  if (item === "Matcha") continue;
  console.log(item);
}
```

### code snipet 3
```javascript
function cekStatus(kode) {
  switch (kode) {
    case 200:
      return "OK";
    case 404:
      return "Tidak ditemukan";
    default:
      return "Status lain";
  }
}
```

### code snipet 4
```javascript
function parseAngka(teks) {
  try {
    const nilai = Number(teks);
    if (Number.isNaN(nilai)) throw new Error("Bukan angka valid");
    return nilai;
  } catch (err) {
    return 0;
  } finally {
    console.log("Proses parsing selesai");
  }
}
```

### code snipet 5
```javascript
const profil = { nama: "Dina", peran: "Editor" };
for (const kunci in profil) {
  console.log(`${kunci}:${profil[kunci]}`);
}
```

## Security and Privacy
- Kata kunci tercadang (*reserved identifiers*) mencegah penimpaan konstruksi bahasa oleh variabel buatan pengguna.
- Penanganan `try...catch...finally` membantu mencegah kebocoran alur saat terjadi kesalahan *runtime*, sedangkan `using` dan `await using` mengelola pelepasan *resource* secara deterministik.

## Technical Summary
- Pernyataan asinkron dan generator (`async function`, `function*`, `async function*`, `for await...of`) mendukung pemrosesan aliran data dan *promise*.
- `import attributes` mengatur cara modul dimuat di luar sekadar jalur impor.
- Pernyataan `debugger` memicu jeda eksekusi bila *debugger* tersedia.

## Spesifications
- Bahasa: JavaScript / ECMAScript (catatan referensi: *Revised July 2025*).
- Cakupan: Deklarasi, kontrol alur, iterasi, modul, error handling, dan *resource management*.

## Compatibility

| Browser | Support | Notes |
| :--- | :---: | :--- |
| Chrome | Supported | Mengacu pada standar ECMAScript / JS Statements di browser modern. |
| Edge | Supported | Didukung penuh pada Chromium/modern Edge. |
| Firefox | Supported | Didukung penuh pada versi modern. |
| Safari | Supported | Didukung penuh pada versi modern. |
| Opera | Supported | Didukung penuh pada versi modern. |

## Reference
- W3Schools. (n.d.). JavaScript statements reference. W3Schools. [https://www.w3schools.com/jsref/jsref_statements.asp]
