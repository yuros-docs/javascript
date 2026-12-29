---
date: "2026-12-28T08:00:00+07:00"
title: "JavaScript Reg Exp Groups"
group: "JavaScript"
sorts: "141"
terms: "Programing"
owner: "Nayla Izzati"
description: "JavaScript regular expression groups including capturing groups, named capturing groups, non-capturing groups, lookahead, and lookbehind."
---

## General
Regular Expression Groups adalah fitur yang memungkinkan pengguna mengelompokkan beberapa karakter menjadi satu. Selain itu, pengguna dapat mengambil bagian tertentu dari hasil pencocokan (match) atau menggunakan kembali teks yang ada.

## Attribute
| Jenis | Sintaks | Keterangan |
|---|---|---|
| Capturing | ``(x)`` | Mencocokkan pola dan menyimpa hasil |
| Named Capturing | ``(?<name>x)`` | Menyimpan hasil pencocokan menggunakan nama tertentu |
| Non-Capturing | ``(?:x)`` | Mengelompokkan pola tanpa menyimpan hasil pencocokan |
| Lookahead | ``(?=x)`` | Mencocokkan pola jika diikuti pola tertentu |
| Lookbehind | ``(?<=x)`` | Mencocokkan pola jika didahului pola tertentu |
| Flag | ``(?flag:x)`` | Mengaktifikan flag tertentu pada pola |

## Example
###  code snipet 1
    let text = "Jakarta Indonesia";
    const pattern = /(\w+) (\w+)/;
    let result = text.match(pattern);
Capturing Groups untuk mengambil kata ``Jakarta`` dan ``Indonesia``
###  code snipet 2
    let text = "Jakarta Indonesia";
    const pattern = /(\w+) (\w+)/;
    let result = text.match(text);
Metode ``exec()`` untuk memperoleh hasil pencocokan pola, hasil pencocokan disimpan dalam bentuk array yang memuat teks secara keseluruhan dan setiap kelompok berhasil diambil.
###  code snipet 3
    const regex = /(\d{4})-(\d{2})/;
    const text = "2026-11-28";
    const match = text.match(regex);
Menggunakan 3 kelompok untuk mengambil bagian tahun, bulan, dan tanggal
###  code snipet 4
    const text = "Name: John Doe";
    const regex = /(?<firstName>\w+) (?<lastName>\w+)/;
    const match = text.match(regex);

    let fName = match.groups.firstName;
    let lName = match.groups.lastName;
Menggunakan Named Capturing Groups untuk memberikan nama pada setiap kelompok. Properti ``groups`` menyimpan hasil pencocokan berdasarkan nama kelompok.
###  code snipet 5
   const pattern = /(?:ha)+/;
Menggunakan Non-Capturing Groups untuk mengelompokkan pola ``ha``, pola tersebut mencocokan teks ``haha`` tanpa menyimpan hasil pencocokan kelompok secara terpisah.
## Security and Privacy
Reg Expression Group tidak berkaitan dengan keamananan dan privasi secara langsung

## Technical Summary
JavaScript Reg Expression Groups memiliki fungsi untuk mengelompokkan pola karakter dalam Regular Expression. Fitur ini mendukung proses pengambilan bagian tertentu dari teks melalui Capturing Groups dan Named Capturing Groups. Fitur ini juga menyediakan Non-Capturing Groups untuk mengelompokkan pola tanpa menyimpan hasil pencocokan.

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang ditetapkan dalam dokumentasi

## Compability
Tidak terdapat informasi kompatibilitas khusus yang dibahas dalan dokumentasi 

## Reference
W3Schools. (n.d.). Reg Expression Groups. Retrieved 28 December 2026, from https://www.w3schools.com/js/js_regexp_groups.asp
