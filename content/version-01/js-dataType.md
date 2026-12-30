---
date: 2026-12-29T19:03:00+07:00
title: "JavaScript Datatypes"
group: "JavaScript"
sorts: 11
terms: "programing"
owner: "Annisa Salsabila"
description: "An Introduction to Data Types in JavaScript, Including Examples of Their Use"
---

## General
Tipe data menentukan jenis nilai yang disimpan dalam variabel JavaScript. Sebuah variabel dapat diisi nilai dengan tipe yang berbeda pada waktu yang berbeda.

## Attribute
Variabel JavaScript dapat menyimpan 8 tipe data, sebagai berikut:
* String
* Number
* Bigint
* Boolean
* Object
* Undefined
* Null
*  Symbol

### JavaScript String
String adalah tipe data yang digunakan untuk menyimpan teks atau karakter, seperti "John Doe".  
String ditulis dengan tanda kutip tunggal atau ganda. Tanda kutip juga dapat digunakan di dalam string, selama jenis tanda kutip tersebut berbeda dengan tanda kutip yang digunakan untuk mengapit teks.  

### JavaScript Numbers  
Semua angka dalam JavaScript disimpan dalam bentuk bilangan desimal (floating point). Penulisan angka dapat dengan atau tanpa angka di belakang koma.  
#### Notasi Eksponensial
Angka yang nilainya sangat besar atau kecil dapat ditulis menggunakan notasi ilmiah (scientific notation) atau notasi eksponensial.

### JavaScript Booleans
Boolean merupakan tipe data yang hanya memiliki dua kemungkinan nilai, yaitu true (benar) dan false (salah). Nilai boolean dari suatu ekspresi digunakan sebagai dasar untuk melakukan perbandingan dalam JavaScript.  
Misalnya, jika diketahui x = 5, tabel berikut menunjukkan hasil dari operasi perbandingan:
| Keterangan | Ekspresi | Hasil |   
| Sama dengan | x == 8 | false |  
| Tidak sama dengan | x != 8 | true |  
| Lebih besar dari | x > 8 | false |  
| Lebih kecil dari | x < 8 | true |  

Semua operator perbandingan JavaScript, seperti ==, !=, <, dan >, akan menghasilkan nilai true atau false berdasarkan kondisi yang dibandingkan.  

### Tipe Data Undefined
Dalam pemrograman, variabel terkadang dibuat tanpa langsung diberikan nilai. Nilai tersebut mungkin akan diperoleh melalui proses perhitungan atau diisi kemudian, misalnya dari masukan pengguna (user input).  
Variabel yang belum memiliki nilai akan memiliki tipe data undefined. Dengan kata lain, jika suatu variabel belum diberi nilai, maka nilai yang dimiliki adalah undefined.  

### Empty Values
Nilai kosong berbeda dengan underfined dan tidak dapat dianggap sebagai hal yang sama.  
String kosong merupakan nilai yang valid dan tetap memiliki tipe data, meskipun tidak berisi karakter apapun.

## Example
### Contoh JavaScript String
```javascript
let buah = "Mangga";
let hewan = "Kucing";
let warna = "Balon ini berwarna 'merah'";
```
### Contoh JavaScript Numbers
```javascript
let nilaiBudi = 87.5;
let usiaTono = 24;
let hargaBuku = 24e5; //Exponential Notation
```
### Contoh JavaScript Booleans
```javascript
let nilai = 80;
let lulus = nilai >=70; 

console.log(lulus);
```
### Contoh Tipe Data Undefined
```javascript
let namaKota;
let warnaPelangi;
```
### Contoh Empty Values
```javascript
let namaSiswa = "";
let mapel = "";
``` 

## Security and Privacy
Masukan pengguna sebaiknya diperiksa tipe datanya sebelum diolah, dan divalidasi kembali di sisi server. Jangan menampilkan data pribadi pengguna di konsol saat memeriksa isi variabel.

## Technical Summary
### Operator `typeof`
Operator JavaScript `typeof` digunakan untuk mengetahui tipe data dari suatu variabel.
Operator ini akan mengembalikan  informasi mengenai tipe data yang dimiliki oleh variabel atau ekspresi.  
Contohnya:  
typeof "John" (string)  
typeof 314 (number)  

## Specifications
| Komponen | Spesifikasi |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript |
| Jumlah tipe data | 8 |
| Tipe primitif | String, Number, BigInt, Boolean, Undefined, Null, Symbol |
| Tipe non-primitif | Object |

## Compability
| Tipe Data | Dukungan |
|---|---|
| String, Number, Boolean, Object, Undefined, Null | Semua browser |
| Symbol | Browser modern (ES2015), tidak didukung Internet Explorer |
| BigInt | Browser modern (ES2020), tidak didukung Internet Explorer |

## Reference
* W3Schools. (n.d.). JavaScript datatypes. https://www.w3schools.com/js/js_types.asp
