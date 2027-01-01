---
date: 2026-12-29 03:50:00 +0700
title: "JS Object Path"
group: "JavaScript"
sorts: 116
terms: "programing"
owner: Ayu Kamila
description: "Understanding how to access JavaScript object properties using dot notation, bracket notation, and nested objects."
---

## General
Dalam JavaScript, object merupakan salah satu konsep penting yang digunakan untuk menyimpan berbagai jenis data. Object dapat menyimpan nilai maupun fungsi di dalam satu struktur. Nilai dan fungsi tersebut disimpan sebagai bagian dari properti objek.
JavaScript Objects Study Path merupakan panduan pembelajaran yang disusun secara bertahap. Materinya dimulai dari pengenalan konsep objek, cara membuat objek, hingga cara menggunakan dan mengelolanya.

### Beginner Learning Path
Pada tingkat pemula, pembelajaran JavaScript Objects terdiri dari enam materi utama.

**1. JavaScript Objects**
Materi pertama membahas pengertian objek dalam JavaScript. Objek dapat menyimpan nilai dan fungsi, sehingga menjadi salah satu konsep dasar yang penting untuk dipahami. 

**2. Object Properties**
Properti merupakan bagian dari objek yang menyimpan informasi berupa pasangan nama dan nilai. Properti dapat ditambahkan, diubah, maupun dihapus sesuai kebutuhan program.

**3. Object Methods**
Method merupakan tindakan atau fungsi yang dapat dilakukan oleh suatu objek. Dalam JavaScript, method adalah fungsi yang disimpan sebagai nilai properti objek.

**4. Object this**
Kata kunci this digunakan untuk merujuk pada objek tertentu. Ketika digunakan di dalam method, this mengacu pada objek yang memanggil method tersebut.

**5. Object Display**
Materi ini membahas beberapa cara menampilkan isi objek JavaScript, yaitu:
- Menampilkan properti berdasarkan namanya.
- Menampilkan properti menggunakan perulangan.
- Menggunakan Object.values().
- Menggunakan JSON.stringify().

**6. Object Constructors**
Object constructor digunakan ketika program membutuhkan banyak objek dengan jenis atau struktur yang sama. Untuk membuat jenis objek tersebut, JavaScript menyediakan fungsi constructor.

### Advanced Learning Path
Setelah memahami materi dasar, pembelajaran dapat dilanjutkan ke tingkat lanjutan yang terdiri dari delapan materi.

**1. Object Definitions**
Membahas beberapa cara membuat objek menggunakan:
- Object Literal.
- Kata kunci new.
- Object.assign().
- Object.create().
- Object.fromEntries().

**2. Object this**
Mempelajari penggunaan this secara lebih mendalam, terutama ketika digunakan di dalam method untuk merujuk pada objek yang menjalankannya.

**3. Object Iterations**
Membahas cara mengambil dan mengolah data dari objek menggunakan beberapa metode, yaitu:
- Object.entries()
- Object.keys()
- Object.values()
- Object.groupBy()

**4. Object Get & Set**
Getter dan setter digunakan untuk membuat object accessors atau properti yang dapat diakses dan diatur melalui fungsi khusus.

**5. Object Management**
Membahas pengelolaan properti objek, seperti memeriksa deskripsi properti serta menambahkan atau mengubah properti.

**6. Object Protection**
Membahas cara melindungi objek agar perubahan tertentu tidak dapat dilakukan, seperti mencegah perubahan nilai, penambahan properti, atau penghapusan properti.

**7. Object Prototypes**
Mempelajari prototype, yaitu mekanisme JavaScript yang memungkinkan objek mewarisi properti dan method dari prototype-nya.

**8. Object Reference**
Materi ini menjadi bagian referensi yang berisi kumpulan method dan properti objek JavaScript.

## Attribute
- **JavaScript Objects:** Struktur yang dapat menyimpan nilai dan fungsi.
- **Object Properties:** Informasi yang dimiliki oleh objek.
- **Object Methods:** Fungsi yang disimpan sebagai properti objek.
- **This:** Kata kunci yang merujuk pada objek.
- **Object Display:** Cara menampilkan isi objek.
- **Object Constructors:** Fungsi untuk membuat objek dengan struktur yang sama.
- **Object Iterations:** Proses mengambil dan mengolah properti objek.
- **Getters and Setters:** Fitur untuk mengatur akses terhadap properti objek.
- **Object Protection:** Fitur untuk membatasi perubahan pada objek.
- **Object Prototypes:** Mekanisme pewarisan properti dan method dalam JavaScript.

## Example
###  code snipet 1: Membuat JavaScript Object
Contoh ini menunjukkan objek sederhana yang menyimpan beberapa informasi dalam bentuk properti.
```
const student = {
    name: "Ayu",
    age: 20,
    major: "Library Science"
};

console.log(student);
```
**Output:**
```
{
    name: "Ayu",
    age: 20,
    major: "Information Science"
}
```
**Penjelasan:** Objek student menyimpan tiga properti, yaitu name, age, dan major. Setiap properti memiliki nilai yang dapat digunakan dalam program.

###  code snipet 2: Menggunakan Object Properties
Properti digunakan untuk menyimpan informasi yang berkaitan dengan suatu objek. Nilai properti dapat diakses maupun diubah.
```
const book = {
    title: "Belajar JavaScript",
    author: "Andi"
};

book.year = 2025;

console.log(book.title);
console.log(book.year);
```
**Output:**
```
Belajar JavaScript
2025
```
**Penjelasan:** Program menambahkan properti year pada objek book. Selanjutnya, nilai properti title dan year ditampilkan.

###  code snipet 3: Menggunakan Object Methods dan This
Method merupakan fungsi yang disimpan di dalam objek. Kata kunci this dapat digunakan untuk mengambil properti dari objek yang menjalankan method tersebut.
```
const person = {
    name: "Ayu",
    greeting: function() {
        return "Halo, nama saya " + this.name;
    }
};

console.log(person.greeting());
```
**Output:**
```
Halo, nama saya Ayu
```
**Penjelasan:** Method greeting() menggunakan this.name untuk mengambil nilai properti name dari objek person.

###  code snipet 4: Menampilkan Object dengan Object.values()
JavaScript menyediakan Object.values() untuk mengambil seluruh nilai properti dari sebuah objek.
```
const student = {
    name: "Ayu",
    age: 20,
    major: "Library Science"
};

const values = Object.values(student);

console.log(values);
```
**Output:**
```
["Ayu", 20, "Library Science"]
```
**Penjelasan:** Object.values() mengambil seluruh nilai properti dari objek student dan mengembalikannya dalam bentuk array.

###  code snipet 5: Membuat Object dengan Constructor
Object constructor dapat digunakan untuk membuat beberapa objek dengan struktur yang sama.
```
function Student(name, age) {
    this.name = name;
    this.age = age;
}

const student1 = new Student("Ayu", 20);
const student2 = new Student("Dina", 21);

console.log(student1.name);
console.log(student2.name);
```
**Output:**
```
Ayu
Dina
```
**Penjelasan:** Fungsi Student() digunakan sebagai constructor untuk membuat objek baru. Kata kunci new menghasilkan objek dengan properti name dan age sesuai nilai yang diberikan.

## Security and Privacy
Pengelolaan objek perlu memperhatikan informasi yang disimpan di dalamnya. Data pribadi atau informasi sensitif sebaiknya tidak ditampilkan secara sembarangan menggunakan metode seperti console.log().
JavaScript juga menyediakan fitur Object Protection untuk membatasi perubahan terhadap objek. Fitur ini membantu mengontrol pengelolaan properti, tetapi tidak menggantikan mekanisme keamanan untuk melindungi data sensitif.

## Technical Summary
JavaScript Objects Study Path merupakan jalur pembelajaran untuk memahami konsep objek secara bertahap. Pada tingkat pemula, materi mencakup pengenalan objek, properti, method, this, cara menampilkan objek, dan object constructor.
Pada tingkat lanjutan, pembelajaran mencakup object definitions, penggunaan this, object iterations, getter dan setter, object management, object protection, prototypes, serta object reference.

## Spesifications
| Spesifikasi | Keterangan |
|---|---|
| Bahasa pemrograman | JavaScript |
| Nama fitur | JavaScript Objects |
| Kategori | Object Path |
| Tingkat pembelajaran | Beginner dan Advanced |
| Materi pemula | 6 topik |
| Materi lanjutan |	8 topik |
| Konsep utama | Object, properties, methods, dan prototypes |
| Tujuan | 	Memahami pembuatan, penggunaan, dan pengelolaan objek |

## Compability
| Teknologi/Fitur | Dukungan atau Hubungan |
|---|---|
| JavaScript Objects | Menjadi dasar seluruh materi Object Path. |
| Object Properties | Digunakan untuk menyimpan informasi dalam objek. |
| Object Methods | 	Memungkinkan objek menjalankan fungsi. |
| Object Constructors | Membantu membuat banyak objek dengan struktur serupa. |
| Object.values() | Mengambil nilai properti objek. |
| Object.entries() | Mengambil pasangan key dan value. |
| Object.keys() | Mengambil nama properti objek. |
| JSON.stringify() | Mengubah objek JavaScript menjadi teks JSON. |
| Object Prototypes | Mendukung pewarisan properti dan method. |

## Reference
- W3Schools. (n.d.). JavaScript Objects. W3Schools – JavaScript Objects. https://www.w3schools.com/js/js_objects.asp
