---
date: 2026-12-27T12:08:00+07:00
title: "JavaScript Loops"
group: "JS Tutorial"
sorts: 1
terms: "Programming, javascript, loops, for loop, while loop, do while, break, continue"
owner: Shofi Naqiyya Zahida
description: "About loops in JavaScript using for, while, do while, break, and continue."
---

## General

JavaScript Loops adalah perulangan yang digunakan untuk menjalankan kode secara berulang kali selama kondisi tertentu masih terpenuhi. Dengan perulangan, kita tidak perlu menulis perintah yang sama berkali-kali.

## Attribute

### 1. For Loop

`for` digunakan untuk melakukan perulangan dengan jumlah yang sudah ditentukan.

Contoh:
```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

Output:
```text
1
2
3
4
5
```

### 2. While Loop

`while` digunakan untuk mengulang kode selama kondisi masih bernilai benar (`true`).

Contoh:
```javascript
let i = 1;

while (i <= 5) {
    console.log(i);
    i++;
}
```

Output:
```text
1
2
3
4
5
```

### 3. Do While Loop

`do while` menjalankan kode terlebih dahulu, kemudian memeriksa kondisinya. Jadi, kode akan dijalankan minimal satu kali.

Contoh:
```javascript
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 5);
```

Output:
```text
1
2
3
4
5
```

### 4. Break

`break` digunakan untuk menghentikan perulangan sebelum selesai.

Contoh:
```javascript
for (let i = 1; i <= 5; i++) {
    if (i == 3) {
        break;
    }
    console.log(i);
}
```

Output:
```text
1
2
```

### 5. Continue

`continue` digunakan untuk melewati satu perulangan tertentu dan melanjutkan ke perulangan berikutnya.

Contoh:
```javascript
for (let i = 1; i <= 5; i++) {
    if (i == 3) {
        continue;
    }
    console.log(i);
}
```

Output:
```text
1
2
4
5
```

## Example

### Code snippet 1 - For Loop
```javascript
for (let i = 1; i <= 3; i++) {
    console.log(i);
}
```

Output:
```text
1
2
3
```

### Code snippet 2 - While Loop
```javascript
let i = 1;

while (i <= 3) {
    console.log(i);
    i++;
}
```

Output:
```text
1
2
3
```

### Code snippet 3 - Do While Loop
```javascript
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 3);
```

Output:
```text
1
2
3
```

### Code snippet 4 - Break
```javascript
for (let i = 1; i <= 5; i++) {
    if (i == 3) break;
    console.log(i);
}
```

Output:
```text
1
2
```

### Code snippet 5 - Continue
```javascript
for (let i = 1; i <= 5; i++) {
    if (i == 3) continue;
    console.log(i);
}
```

Output:
```text
1
2
4
5
```

## Security and Privacy

JavaScript Loops tidak secara langsung menyediakan mekanisme keamanan dan perlindungan privasi. Namun, penggunaannya perlu memperhatikan beberapa hal:

- Perhatikan kondisi perulangan agar tidak terjadi infinite loop yang dapat menghambat kinerja aplikasi.
- Hindari memproses data sensitif secara berlebihan atau menampilkan informasi pribadi melalui perulangan.
- Pastikan data yang diproses telah divalidasi sebelum digunakan.
- Gunakan kondisi penghentian yang tepat agar penggunaan sumber daya komputer tetap efisien.

## Technical Summary

JavaScript Loops digunakan untuk menjalankan kode secara berulang berdasarkan kondisi tertentu. Jenis perulangan yang dibahas meliputi `for`, `while`, dan `do while`. Selain itu, terdapat `break` untuk menghentikan perulangan dan `continue` untuk melewati satu perulangan tertentu.

## Spesifications

Spesifikasi teknologi yang digunakan meliputi:

- Programming Language: JavaScript.
- Loop Statements: `for`, `while`, dan `do while`.
- Control Statements: `break` dan `continue`.
- Condition: Menggunakan ekspresi Boolean untuk menentukan kelanjutan perulangan.
- Increment and Decrement: Menggunakan operator seperti `++` dan `--` untuk mengubah nilai penghitung.
- Standard: ECMAScript (ECMA-262).

## Compability

| Component | Compatibility |
|---|---|
| JavaScript | Mendukung penggunaan perulangan for, while, dan do while. |
| ECMAScript | Mendefinisikan aturan penggunaan loop dan control statements. |
| Google Chrome | Mendukung JavaScript Loops. |
| Mozilla Firefox | Mendukung JavaScript Loops. |
| Microsoft Edge | Mendukung JavaScript Loops. |
| Safari | Mendukung JavaScript Loops. |
| Node.js | Mendukung penggunaan JavaScript Loops. |
| Web Browser | Dapat menjalankan perulangan JavaScript pada browser yang mendukung JavaScript. |

## Reference
W3Schools. (n.d.). *JavaScript loops*. [W3Schools.](https://www.w3schools.com/js/js_loops.asp)

Mozilla. (n.d.). *Loops and iteration*. [MDN Web Docs.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)

Ecma International. (n.d.). *ECMAScript language specification*. [ECMA.](https://tc39.es/ecma262/)
