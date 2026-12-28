---
date: 2026-12-26 15:00+07:00
title: "JS RegExp Metachars"
group: "JS Tutorial"
sorts: 142
terms: "programing"
owner: Azmia El Fakhira Averus
description: “A detailed discussion of metacharacters in JavaScript regular expressions (\d, \D, \w, \W, \s, \S, \ddd, \xhh, and \uhhhh) with a basic overview of regular expressions based on W3Schools.”
---

## General
Pembahasan utamanya berfokus pada **metacharacters**, yaitu karakter khusus di dalam pola *regular expression* yang memiliki makna pencocokan di luar karakter harfiahnya. Walaupun dasar `RegExp` (sintaks `/pattern/flags`, *flag* seperti `g` dan `i`, serta metode string seperti `match()`, `replace()`, dan `search()`) tetap menjadi wadah eksekusinya, inti materinya terletak pada pintasan kelas karakter seperti digit (`\d`), karakter kata (`\w`), spasi/whitespace (`\s`), kebalikannya (`\D`, `\W`, `\S`), serta escape berbasis oktal (`\ddd`), heksadesimal (`\xhh`), dan Unicode (`\uhhhh`).

## Attribute
| Atribut / Elemen | Deskripsi |
| :--- | :--- |
| **`\d` / `\D`** | Mencocokkan digit angka (`0-9`) / selain digit |
| **`\w` / `\W`** | Mencocokkan karakter kata (`a-z`, `A-Z`, `0-9`, `_`) / selain karakter kata |
| **`\s` / `\S`** | Mencocokkan spasi, tab, atau baris baru / selain whitespace |
| **`\ddd`** | Mencocokkan karakter berdasarkan nomor oktal |
| **`\xhh`** | Mencocokkan karakter berdasarkan kode heksadesimal 2 digit |
| **`\uhhhh`** | Mencocokkan karakter Unicode berdasarkan kode hex 4 digit |

## Example

### code snipet 1
```javascript
const struk = "Total Rp45.000 (2 item)";
console.log(struk.match(/\d/g));
console.log(struk.replace(/\D/g, ""));
```

### code snipet 2
```javascript
const username = "user_99!#";
console.log(username.match(/\w/g));
console.log(username.match(/\W/g));
```

### code snipet 3
```javascript
const teks = "Baris 1\tBaris 2\nBaris 3";
console.log(teks.replace(/\s+/g, " "));
console.log(teks.match(/\S+/g));
```

### code snipet 4
```javascript
const label = "Harga: 100";
console.log(label.replace(/\x48/g, "h"));
```

### code snipet 5
```javascript
const sapaan = "Halo Ruang Kerja";
console.log(sapaan.match(/\u0052/g));
```

## Security and Privacy
- Pembersihan karakter non-kata (`\W`) atau non-digit (`\D`) membantu menormalkan input, namun tidak boleh dijadikan satu-satunya pertahanan terhadap injeksi.
- Karakter *whitespace* tersembunyi (`\s`) perlu diperhatikan saat memvalidasi *token*, *username*, atau *path*.

## Technical Summary
- Metacharacters berbasis *escape* (`\d`, `\w`, `\s`) meringkas pola berulang dibanding menulis rentang karakter manual.
- Huruf kapital pada pasangan *escape* (`\D`, `\W`, `\S`) bertindak sebagai komplemen logisnya.
- Escape heksadesimal (`\xhh`) dan Unicode (`\uhhhh`) berguna untuk mencocokkan karakter kontrol atau simbol spesifik.

## Spesifications
- Bahasa: JavaScript (`RegExp` metacharacters, catatan revisi Juli 2025 pada materi).
- Escape numerik: Oktal `\ddd`, Hex `\xhh`, Unicode `\uhhhh`.

## Compability
- Didukung luas oleh mesin JavaScript modern di *browser* dan Node.js.
- Perilaku `\w` tetap mengikuti set ASCII alfanumerik + `_` di JavaScript standar.

## Reference
- W3Schools. (n.d.). JavaScript RegExp metacharacters. W3Schools. https://www.w3schools.com/js/js_regexp_metacharacters.asp
