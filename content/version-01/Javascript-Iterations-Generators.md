---
date: 2026-12-29T03:46:00+07:00
title: "JS Generators"
group: "JavaScript"
sorts: 84
terms: "programing"
owner: Ayu Kamila
description: "Understanding generators in JavaScript, how to produce multiple values ​​using `yield`, and how to control the iteration process with `next()`."
---

## General
Dalam JavaScript, Generator merupakan jenis fungsi khusus yang dapat menghasilkan beberapa nilai secara bertahap. Berbeda dengan fungsi biasa yang umumnya mengembalikan satu nilai menggunakan return, generator dapat menghasilkan nilai satu per satu menggunakan kata kunci yield.
Generator memiliki kemampuan untuk menghentikan sementara proses eksekusi dan melanjutkannya kembali ketika dibutuhkan. Dengan begitu, program tidak harus menjalankan seluruh instruksi sekaligus.

### Membuat Generator Function
Generator function dibuat menggunakan kata kunci function*. Tanda bintang (*) menjadi pembeda antara fungsi biasa dan fungsi generator.
```
function* myGenerator() {
    yield 1;
    yield 2;
    yield 3;
}
```
Pada contoh tersebut, myGenerator() merupakan generator function yang menghasilkan tiga nilai, yaitu 1, 2, dan 3. Setiap nilai akan diberikan secara bergantian ketika generator dijalankan.

### Generator Object
Ketika generator function dipanggil, JavaScript tidak langsung menjalankan seluruh isi fungsi. Sebaliknya, pemanggilan tersebut menghasilkan sebuah objek yang disebut Generator Object.
Objek ini dapat digunakan untuk mengontrol proses eksekusi generator melalui metode next().
```
function* myGenerator() {
    yield 1;
    yield 2;
}

const generator = myGenerator();

console.log(generator.next());
```
**Output:**
```
{ value: 1, done: false }
```
Hasil pemanggilan next() berupa objek yang memiliki dua properti, yaitu value dan done. Properti value berisi nilai yang dihasilkan, sedangkan done menunjukkan apakah proses generator sudah selesai.

### Penggunaan Yield
Kata kunci yield digunakan untuk menghasilkan nilai sekaligus menghentikan sementara eksekusi generator.
Ketika metode next() dipanggil kembali, generator akan melanjutkan proses dari posisi terakhir ketika berhenti.
```
function* myGenerator() {
    yield "Pertama";
    yield "Kedua";
    yield "Ketiga";
}

const generator = myGenerator();

console.log(generator.next().value);
console.log(generator.next().value);
console.log(generator.next().value);
```
**Output:**
```
Pertama
Kedua
Ketiga
```
Setiap pemanggilan next() akan melanjutkan eksekusi hingga menemukan yield berikutnya. Dengan cara ini, generator dapat menghasilkan nilai secara bertahap.

### Generator dengan For...Of
Generator Object juga dapat digunakan dalam perulangan for...of. Perulangan tersebut akan mengambil setiap nilai yang dihasilkan generator sampai prosesnya selesai.
```
function* myGenerator() {
    yield 1;
    yield 2;
    yield 3;
}

for (let value of myGenerator()) {
    console.log(value);
}
```
**Output:**
```
1
2
3
```
Penggunaan for...of memudahkan pengambilan seluruh nilai generator tanpa harus memanggil next() secara manual.

### Metode pada Generator Object
Generator Object menyediakan beberapa metode untuk mengatur proses eksekusinya.
| Metode | Fungsi |
|---|---|
| next() | Melanjutkan eksekusi generator hingga menemukan yield berikutnya. |
| return() | Mengakhiri proses generator dan memberikan nilai tertentu. |
| throw() | Melemparkan kesalahan ke dalam proses generator. |

Ketiga metode tersebut memberikan kendali terhadap jalannya generator sehingga proses iterasi dapat diatur sesuai kebutuhan program.

## Attribute
- **Generator Function:** Fungsi khusus yang dibuat menggunakan sintaks function*.
- **Generator Object:** Objek yang dihasilkan ketika generator function dipanggil.
- **Yield:** Kata kunci untuk menghasilkan nilai dan menghentikan sementara eksekusi.
- **Next():** Metode untuk melanjutkan eksekusi generator.
- **Value:** Properti yang menyimpan nilai hasil generator.
- **Done:** Properti boolean yang menunjukkan apakah proses generator telah selesai.
- **For...Of:** Perulangan yang dapat digunakan untuk mengambil nilai dari generator.
- **Return():** Metode untuk mengakhiri proses generator.
- **Throw():** Metode untuk melemparkan kesalahan ke dalam generator.

## Example
###  code snipet 1: Membuat Generator Function
Contoh ini menunjukkan cara membuat generator function sederhana yang menghasilkan beberapa angka menggunakan yield.
```
function* myGenerator() {
    yield 10;
    yield 20;
    yield 30;
}

const generator = myGenerator();

console.log(generator.next().value);
console.log(generator.next().value);
console.log(generator.next().value);
```
**Output:**
```
10
20
30
```
**Penjelasan:** Fungsi myGenerator() menghasilkan tiga nilai secara bertahap. Setiap pemanggilan next() akan mengambil nilai berikutnya dari generator. Properti .value digunakan untuk menampilkan nilai yang dihasilkan.

###  code snipet 2: Menggunakan Next() dan Done
Metode next() tidak hanya menghasilkan nilai, tetapi juga memberikan informasi mengenai status proses generator melalui properti done.
```
function* myGenerator() {
    yield "Belajar";
    yield "JavaScript";
}

const generator = myGenerator();

console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
```
**Output:**
```
{ value: 'Belajar', done: false }
{ value: 'JavaScript', done: false }
{ value: undefined, done: true }
```
**Penjelasan:** Pada pemanggilan pertama dan kedua, generator masih memiliki nilai untuk diberikan sehingga done bernilai false. Pada pemanggilan ketiga, seluruh proses telah selesai sehingga done berubah menjadi true.

###  code snipet 3: Menggunakan For...Of pada Generator
Generator dapat dikombinasikan dengan perulangan for...of untuk mengambil seluruh nilai yang dihasilkan tanpa memanggil next() satu per satu.
```
function* fruitGenerator() {
    yield "Apel";
    yield "Jeruk";
    yield "Mangga";
}

for (let fruit of fruitGenerator()) {
    console.log(fruit);
}
```
**Output:**
```
Apel
Jeruk
Mangga
```
**Penjelasan:** Fungsi fruitGenerator() menghasilkan tiga nama buah. Perulangan for...of mengambil setiap nilai secara berurutan dan menampilkannya sampai generator selesai.

###  code snipet 4: Menggunakan Return() pada Generator
Metode return() digunakan untuk mengakhiri proses generator lebih awal dan memberikan nilai tertentu sebagai hasil akhirnya.
```
function* myGenerator() {
    yield "Nilai pertama";
    yield "Nilai kedua";
    yield "Nilai ketiga";
}

const generator = myGenerator();

console.log(generator.next());
console.log(generator.return("Proses selesai"));
console.log(generator.next());
```
**Output:**
```
{ value: 'Nilai pertama', done: false }
{ value: 'Proses selesai', done: true }
{ value: undefined, done: true }
```
**Penjelasan:** Pemanggilan next() pertama menghasilkan nilai pertama. Selanjutnya, return() mengakhiri generator dan memberikan nilai "Proses selesai". Setelah generator berakhir, pemanggilan next() berikutnya tidak akan menghasilkan nilai tambahan.

###  code snipet 5: Menggunakan Throw() pada Generator
Metode throw() digunakan untuk memasukkan kesalahan ke dalam proses generator. Kesalahan tersebut dapat ditangani menggunakan try...catch.
```
function* myGenerator() {
    try {
        yield "Proses dimulai";
        yield "Proses berjalan";
    } catch (error) {
        yield "Terjadi kesalahan: " + error;
    }
}

const generator = myGenerator();

console.log(generator.next().value);
console.log(generator.throw("Data tidak valid").value);
```
**Output:**
```
Proses dimulai
Terjadi kesalahan: Data tidak valid
```
**Penjelasan:** Generator pertama kali menghasilkan pesan "Proses dimulai". Selanjutnya, metode throw() memasukkan kesalahan ke dalam generator. Kesalahan tersebut ditangkap oleh blok catch, kemudian generator menghasilkan pesan yang menjelaskan kesalahan tersebut.

## Security and Privacy
Generator dapat membantu mengelola data secara bertahap karena nilai tidak harus dihasilkan sekaligus. Hal ini dapat berguna ketika program menangani kumpulan data yang besar atau proses iterasi yang panjang.
Namun, penggunaan generator tetap perlu memperhatikan keamanan data. Informasi sensitif seperti kata sandi, token akses, dan data pribadi sebaiknya tidak ditampilkan melalui console.log().
Selain itu, penggunaan metode throw() perlu disertai penanganan kesalahan yang tepat agar kesalahan program tidak menyebabkan proses berjalan secara tidak terduga.

## Technical Summary
Generator merupakan fungsi khusus dalam JavaScript yang dapat menghasilkan beberapa nilai secara bertahap menggunakan kata kunci yield. Generator function dibuat menggunakan sintaks function* dan ketika dipanggil akan menghasilkan Generator Object.
Proses generator dapat dikendalikan menggunakan metode next(), return(), dan throw(). Hasil pemanggilan next() memiliki properti value untuk menyimpan nilai dan done untuk menunjukkan status penyelesaian proses.
Generator juga mendukung perulangan for...of, sehingga nilai yang dihasilkan dapat diambil secara berurutan. Kemampuan menghentikan sementara dan melanjutkan eksekusi membuat generator berguna untuk membangun iterator khusus dan mengelola aliran data.

## Spesifications
| Spesifikasi | Keterangan |
|---|---|
| Bahasa pemrograman | JavaScript |
| Nama fitur | Generators |
| Kategori | Iterations |
| Sintaks deklarasi | function* |
| Kata kunci utama |	yield |
| Objek hasil | Generator Object |
| Metode utama | next(), return(), throw() |
| Properti hasil | value dan done |
| Standar pengenalan | for...of |
| Perulangan pendukung | ECMAScript 2015 (ES6) |
| Fungsi utama | Menghasilkan nilai secara bertahap dan mengontrol proses iterasi |

## Compability
| Teknologi/Fitur | Dukungan atau Hubungan |
|---|---|
| JavaScript ES6 | Generator diperkenalkan sebagai bagian dari ECMAScript 2015. |
| Iterator | Generator Object mengikuti protokol iterator sehingga dapat digunakan untuk proses iterasi. |
| For...Of | Dapat digunakan untuk mengambil nilai generator secara berurutan. |
| Arrays | Generator dapat menghasilkan nilai dari array menggunakan yield*. |
| Strings | Generator dapat meneruskan karakter string menggunakan yield*. |
| Promises | Generator pernah digunakan bersama Promise untuk mengelola operasi asynchronous. |
| Async/Await | Menjadi pendekatan yang lebih umum untuk menangani proses asynchronous dalam JavaScript modern. |
| Browser Modern | Generator didukung oleh browser modern yang mendukung ECMAScript 2015 atau lebih baru. |

## Reference
- W3Schools. (n.d.). JavaScript generators. https://www.w3schools.com/js/js_generators.asp
