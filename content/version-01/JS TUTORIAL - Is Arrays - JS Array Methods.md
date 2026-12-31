---
date: 2026-12-27T11:15:00+07:00
title: "JavaScript Array Methods"
group: "JavaScript"
sorts: 2
terms: "programming"
owner: "Firsya Faridah"
description: "Methods for reading, changing, combining, and slicing JavaScript arrays."
---

## General
Array adalah satu variabel yang menyimpan banyak nilai secara berurutan. Posisinya
(indeks) dihitung mulai dari 0. JavaScript menyediakan method, yaitu fungsi bawaan, 
untuk mengolah isinya.
- length (Membaca): jumlah elemen (properti, bukan method)
- toString (Membaca): Mengubah array menjadi teks berpemisah komentar
- at() (Membaca): Mengambil elemen pada indeks tertentu
- join() (Membaca): Menyambung elemen dengan pemisah pilihan
- push() / pop() (Tambah/hapus): Menambah/menghapus elemen di akhir
- unshift()/shift() (Tambah/hapus): Menambah/menghapus elemen di awal
- concat() (Gabung): Menggabungkan menjadi array baru
- flat() (Gabung): Meratakan array di dalam array
- flatMap() (Gabung): Memetakan tiap elemen lalu Meratakan
- splice() (Potong/sisip): menghapus atau menyisipkan pada array asli
- toSpliced() (Potong/sisip): Seperti splice(), tetapi hasilnya array baru
- slice() (Potong/sisip): Menyalin sebagian menjadi array baru
- copyWithin() (Salin): Menimpa elemen dengan salinan dari posisi lain
- Array.isArray() (Cek): Mengecek apakah suatu nilai adalah array
Elemen juga bisa diganti langsung lewat indeks, misalnya buah[0] = "Kiwi". operator
delete sebaiknya dihindari karena meninggalkan tempat kosong. 

## Contoh dari w3school
Membaca isi array
const buah = ["Pisang", "Jeruk", "Apel", "Mangga"];
console.log(buah.length);
console.log(buah.toString());
console.log(buah.at(2));
console.log(buah.join(" * "));
 
Output:
4
Pisang,Jeruk,Apel,Mangga
Apel
Pisang * Jeruk * Apel * Mangga

## Attribute
- Prasyarat: variabel dan array
- Indeks dimulai dari 0
- Tingkat materi: pemula

## Example
1. Code snippet 1: Daftar belanja
const belanja = ["beras", "telur"];
belanja.push("minyak");
console.log(belanja,join(", "));
console.log(belanja.length);

Output:
beras, telur, minyak
3

2. Code snippet 2: Antrean
const antrean = ["Andi", "Bela", "Caca"];
const dipanggil = antrean.shift();
console.log(dipanggil);
console.log(antrean,join(", "));

Output:
Andi
Bela, Caca 

3.Code snippet 3: Juara tiga besar
const peringkat = ["Dina", "Eko", "Fajar", "Gita", "Hana",]
console.log(peringkat.slice(0, 3).join(", "));

Output:
Dina, Eko, Fajar

4. Code snippet 4: Mengganti jadwal
const jadwal = ["Matematika", "Olahraga", "Biologi"];
jadwal.splice(1, 1, "Fisika");
console.log(jadwal.join(", "));

Output:
Matematika, Fisika, Biologi

5. Code snippet 5: Gabung playlist
const pagi = ["Lagu A", "Lagu B"];
const malam = ["Lagu C"];
console.log(pagi.concat(malam).join(" - "));

Output:
Lagu A - Lagu B - Lagu Caca

## Security and Privacy
Tidak ada 

## Technical Summary
- Mengubah array asli: push, pop, shift, unshift, splice, copyWithin
- menghasilkan nilai baru: concat, slice, flat, flatMap, toSpliced, join

## Spesifications
Mengikuti standar ECMAScript: flat() dan flatMap() (ES2019), at() (ES2022),
toSpliced() (ES2023);

## Compability
- Challenge, Edge: 110 ke atas
- Firefox: 115 ke atas
- Safari: 16 ke atas
- Node.js: 20 ke atas

## Reference: W3Schools. (n.d.). *JavaScript array methods*. https://www.w3schools.com/js/js_array_methods.asp
