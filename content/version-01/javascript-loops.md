---
date: 2026-12-27 12:08:00 +0700
title: JavaScript Loops
group: JS TUtorial
sorts: 1
terms: Programming, javascript, loops, for loop, while loop, do while, break, continue
owner: Shofi Naqiyya Zahida
description: About loops in JavaScript using for, while, do while, break, and continue.
---
## General
JavaScript Loops adalah perulangan yang digunakan untuk menjalankan kode secara berulang kali selama kondisi tertentu masih terpenuhi. Dengan perulangan, kita tidak perlu menulis perintah yang sama berkali-kali.
## Attributes
### 1. For Loop
`for` digunakan untuk melakukan perulangan dengan jumlah yang sudah ditentukan.
Contoh:
```
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```
Output:
```
1
2
3
4
5
```
### 2. While Loop
`while` digunakan untuk mengulang kode selama kondisi masih bernilai benar (`true`).

Contoh:
```
let i = 1;

while (i <= 5) {
    console.log(i);
    i++;
}
```
Output:
```
1
2
3
4
5
```
### 3. Do While Loop
`do while` menjalankan kode terlebih dahulu, kemudian memeriksa kondisinya. Jadi, kode akan dijalankan minimal satu kali.

Contoh:
```
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 5);
```
Output:
```
1
2
3
4
5
```
### 4. Break
`break` digunakan untuk menghentikan perulangan sebelum selesai.

Contoh:
```
for (let i = 1; i <= 5; i++) {
    if (i == 3) {
        break;
    }
    console.log(i);
}
```
Output:
```
1
2
```
### 5. Continue

continue digunakan untuk melewati satu perulangan tertentu dan melanjutkan ke perulangan berikutnya.

Contoh:
```
for (let i = 1; i <= 5; i++) {
    if (i == 3) {
        continue;
    }
    console.log(i);
}
```
Output:
```
1
2
4
5
```
## Example
### Code snippet 1 - For Loop
```
for (let i = 1; i <= 3; i++) {
    console.log(i);
}
```
Output:
```
1
2
3
```
### Code snippet 2 - While Loop
```
let i = 1;

while (i <= 3) {
    console.log(i);
    i++;
}
```
Output:
```
1
2
3
```
### Code snippet 3 - Do While Loop
```
let i = 1;

do {
    console.log(i);
    i++;
} while (i <= 3);
```
Output:
```
1
2
3
```
### Code snippet 4 - Break
```
for (let i = 1; i <= 5; i++) {
    if (i == 3) break;
    console.log(i);
}
```
Output:
```
1
2
```
### Code snippet 5 - Continue
```
for (let i = 1; i <= 5; i++) {
    if (i == 3) continue;
    console.log(i);
}
```
Output:
```
1
2
4
5
```
## Technical Summary
JavaScript Loops digunakan untuk menjalankan kode secara berulang berdasarkan kondisi tertentu. Jenis perulangan yang dibahas meliputi `for`, `while`, dan `do while`. Selain itu, terdapat `break` untuk menghentikan perulangan dan `continue` untuk melewati satu perulangan tertentu.
## Reference
W3Schools. (n.d.). _JavaScript loops_. [W3schools.](https://www.w3schools.com/js/js_loops.asp)
