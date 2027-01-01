---
date: 2026-12-29 04:00:00 +0700
title: "JS Best Practices"
group: "JavaScript"
sorts: 166
terms: "programing"
owner: Ayu Kamila
description: "Understanding best practices in JavaScript-from variable usage, declarations, and data types to writing more secure code."
---

## General
JavaScript Best Practices merupakan kumpulan panduan atau praktik yang disarankan dalam menulis kode JavaScript. Praktik ini bertujuan agar kode menjadi lebih rapi, mudah dibaca, dan mengurangi kemungkinan terjadinya kesalahan ketika program dijalankan.
Dalam JavaScript, terdapat beberapa kebiasaan yang perlu diperhatikan, seperti menghindari penggunaan variabel global, selalu mendeklarasikan variabel lokal, menempatkan deklarasi di bagian atas, serta memberikan nilai awal pada variabel. Selain itu, programmer juga perlu memahami penggunaan var, let, dan const, memperhatikan perubahan tipe data otomatis, serta menggunakan operator perbandingan yang tepat.

### Menghindari Variabel Global (Avoid Global Variables)
Variabel global merupakan variabel yang dapat digunakan dari berbagai bagian dalam program. W3Schools menyarankan untuk meminimalkan penggunaan variabel global, termasuk pada semua jenis tipe data, objek, maupun fungsi.
Penggunaan variabel global secara berlebihan dapat menimbulkan masalah karena variabel dan fungsi tersebut berpotensi tertimpa oleh skrip lain yang menggunakan nama yang sama. Hal ini dapat menyebabkan perubahan nilai atau perilaku program yang tidak diinginkan.
Sebagai alternatif, programmer disarankan menggunakan variabel lokal. Selain itu, W3Schools juga menyarankan untuk mempelajari penggunaan closures dalam pengelolaan variabel.

### Selalu Mendeklarasikan Variabel Lokal (Always Declare Local Variables)
Variabel yang digunakan di dalam fungsi sebaiknya selalu dideklarasikan sebagai variabel lokal. Deklarasi variabel dapat menggunakan kata kunci var, let, atau const.
Jika variabel digunakan tanpa kata kunci deklarasi tersebut, variabel dapat menjadi variabel global. Hal ini dapat menyebabkan variabel tidak sengaja digunakan atau diubah dari bagian program lainnya.
Dalam strict mode, JavaScript tidak mengizinkan penggunaan variabel yang belum dideklarasikan. Oleh karena itu, setiap variabel yang digunakan dalam fungsi perlu dideklarasikan terlebih dahulu agar cakupannya lebih jelas.

### Menempatkan Deklarasi di Bagian Atas (Declarations on Top)
W3Schools menyarankan agar seluruh deklarasi variabel ditempatkan di bagian awal setiap skrip atau fungsi. Kebiasaan ini merupakan praktik penulisan kode yang baik karena membuat susunan program lebih teratur.
Dengan menempatkan deklarasi di bagian atas, programmer dapat menemukan variabel lokal dengan lebih mudah. Cara ini juga membantu menghindari terbentuknya variabel global yang tidak disengaja dan mengurangi kemungkinan deklarasi ulang yang tidak diperlukan.
Praktik tersebut juga berlaku pada variabel yang digunakan dalam perulangan (loop).
Contoh:
```
let firstName, lastName, price, discount, fullPrice;

firstName = "John";
lastName = "Doe";
price = 19.90;
discount = 0.10;
fullPrice = price - discount;
```
Pada contoh tersebut, seluruh variabel dideklarasikan terlebih dahulu di bagian atas. Setelah itu, masing-masing variabel diberikan nilai dan digunakan dalam perhitungan.

### Memberikan Nilai Awal pada Variabel (Initialize Variables)
Inisialisasi variabel merupakan proses memberikan nilai awal ketika variabel dideklarasikan. W3Schools menyarankan agar variabel diinisialisasi sejak awal untuk membuat kode lebih bersih dan menghindari nilai yang belum ditentukan atau undefined.
Selain itu, inisialisasi membantu programmer mengetahui tujuan penggunaan dan jenis data yang akan disimpan dalam variabel.
Contohnya, variabel untuk menyimpan teks dapat diberikan nilai awal berupa string kosong (""), variabel angka menggunakan 0, sedangkan array dan objek dapat menggunakan [] dan {}.
```
let firstName = "";
let price = 0;
const myArray = [];
const myObject = {};
```
Pada contoh tersebut, setiap variabel langsung diberikan nilai awal sesuai dengan jenis data yang akan digunakan.

### Deklarasi Ulang Variabel JavaScript (Re-Declaring JavaScript Variables)
Deklarasi ulang merupakan proses mendeklarasikan kembali variabel yang sebelumnya sudah dibuat. Dalam JavaScript, aturan deklarasi ulang berbeda berdasarkan kata kunci yang digunakan.
Variabel yang menggunakan var dapat dideklarasikan kembali tanpa menghilangkan nilai yang sebelumnya tersimpan. Namun, W3Schools menunjukkan bahwa praktik tersebut tidak direkomendasikan.
Sementara itu, variabel yang menggunakan let dan const tidak dapat dideklarasikan ulang dalam cakupan yang sama. Jika programmer mencoba mendeklarasikannya kembali, JavaScript akan menghasilkan kesalahan.
Contoh:
```
var carName = "Volvo";
var carName;
```
Pada contoh tersebut, nilai carName tetap menyimpan "Volvo" meskipun variabel dideklarasikan kembali menggunakan var.

### Mendeklarasikan Objek dengan const (Declare Objects with const)
Objek dalam JavaScript disarankan untuk dideklarasikan menggunakan const. Penggunaan const bertujuan mencegah perubahan tipe data variabel secara tidak sengaja.
Misalnya, variabel yang awalnya menyimpan objek tidak dapat ditetapkan ulang menjadi sebuah string jika menggunakan const.
Namun, penggunaan const tidak membuat seluruh properti objek menjadi tidak dapat diubah. Properti di dalam objek masih dapat diperbarui, tetapi variabel objeknya tidak dapat ditetapkan ulang dengan nilai lain.

### Mendeklarasikan Array dengan const (Declare Arrays with const)
Sama seperti objek, array juga disarankan untuk dideklarasikan menggunakan const. Tujuannya adalah mencegah perubahan tipe data yang tidak disengaja.
Contohnya, variabel yang awalnya menyimpan array tidak dapat ditetapkan ulang menjadi angka. Namun, elemen yang terdapat di dalam array masih dapat diubah.
Dengan menggunakan const, programmer dapat menjaga agar variabel tetap merujuk pada array yang sama selama program dijalankan.

### Tidak Menggunakan new Object() (Don't Use new Object())
W3Schools menyarankan untuk menghindari penggunaan konstruktor new jika tersedia cara penulisan yang lebih sederhana. Penggunaan nilai primitif dan bentuk literal dapat membuat kode lebih ringkas dan mudah dibaca.
Beberapa bentuk penulisan yang disarankan adalah:
- Gunakan "" daripada new String().
- Gunakan 0 daripada new Number().
- Gunakan false daripada new Boolean().
- Gunakan {} daripada new Object().
- Gunakan [] daripada new Array().
- Gunakan /()/ daripada new RegExp().
- Gunakan function(){} daripada new Function().
Dengan menggunakan bentuk penulisan tersebut, programmer dapat menghindari pembuatan objek menggunakan konstruktor yang sebenarnya tidak diperlukan.

### Memperhatikan Konversi Tipe Data Otomatis (Beware of Automatic Type Conversions)
JavaScript merupakan bahasa pemrograman dengan tipe data yang fleksibel (loosely typed). Artinya, sebuah variabel dapat menyimpan berbagai jenis tipe data dan tipe datanya dapat berubah selama program dijalankan.
W3Schools mengingatkan bahwa konversi tipe data otomatis dapat menghasilkan nilai yang tidak sesuai dengan harapan. Misalnya, operasi penjumlahan antara angka dan string dapat mengubah angka menjadi teks.
Contohnya:
```
let x = 5 + 7;
x = 5 + "7";
x = 5 - "7";
```
Pada contoh tersebut, operasi 5 + 7 menghasilkan angka 12, sedangkan 5 + "7" menghasilkan string "57". Sementara itu, 5 - "7" menghasilkan angka -2 karena JavaScript mengonversi string menjadi angka dalam operasi pengurangan.
Jika operasi matematika menggunakan teks yang tidak dapat dikonversi menjadi angka, hasilnya dapat berupa NaN (Not a Number).
Oleh karena itu, programmer perlu memperhatikan jenis data yang digunakan dalam operasi agar hasil program sesuai dengan yang diharapkan.

### Menggunakan Perbandingan === (Use === Comparison)
JavaScript memiliki operator perbandingan == dan ===. Keduanya digunakan untuk membandingkan nilai, tetapi memiliki cara kerja yang berbeda.
Operator == melakukan konversi tipe data sebelum membandingkan dua nilai. Akibatnya, nilai dengan tipe data berbeda masih dapat menghasilkan true jika dianggap setara setelah konversi.
Sementara itu, operator === membandingkan nilai sekaligus tipe datanya tanpa melakukan konversi otomatis.
Contohnya:
```
console.log(1 == "1");
console.log(1 === "1");
```
Hasil dari perbandingan pertama adalah true, sedangkan perbandingan kedua menghasilkan false karena angka 1 dan teks "1" memiliki tipe data berbeda.
W3Schools menyarankan penggunaan === agar proses perbandingan lebih jelas dan menghindari kesalahan akibat konversi tipe data otomatis.

### Menggunakan Nilai Default pada Parameter (Use Parameter Defaults)
Ketika sebuah fungsi dipanggil tanpa memberikan seluruh argumen yang dibutuhkan, parameter yang tidak menerima nilai akan memiliki nilai undefined.
Nilai undefined dapat menyebabkan program tidak berjalan sesuai harapan. Oleh karena itu, W3Schools menyarankan pemberian nilai bawaan (default value) pada parameter fungsi.
Salah satu caranya adalah memeriksa apakah parameter bernilai undefined, kemudian memberikan nilai pengganti. JavaScript juga mendukung penulisan nilai default secara langsung pada definisi fungsi sejak ECMAScript 2015.
Contoh:
```
function myFunction(a = 1, b = 1) {
    return a + b;
}
```
Pada contoh tersebut, parameter a dan b memiliki nilai awal sebesar 1. Jika fungsi dipanggil tanpa memberikan argumen, kedua parameter akan menggunakan nilai bawaan tersebut.

### Mengakhiri Switch dengan Default (End Your Switches with Defaults)
Pernyataan switch digunakan untuk menjalankan instruksi berdasarkan nilai yang sesuai dengan salah satu pilihan case.
W3Schools menyarankan agar setiap pernyataan switch selalu diakhiri dengan bagian default, meskipun programmer merasa bagian tersebut tidak diperlukan.
Bagian default berfungsi menangani kondisi ketika tidak ada nilai case yang sesuai. Dengan demikian, program tetap memiliki tindakan alternatif ketika menerima nilai yang tidak termasuk dalam pilihan yang tersedia.

### Menghindari Number, String, dan Boolean sebagai Objek (Avoid Number, String, and Boolean as Objects)
JavaScript memiliki tipe data primitif seperti Number, String, dan Boolean. W3Schools menyarankan agar ketiga jenis data tersebut digunakan sebagai nilai primitif, bukan dibuat menjadi objek menggunakan konstruktor seperti new Number(), new String(), dan new Boolean().

Penggunaan objek untuk membungkus tipe data tersebut dapat memperlambat proses eksekusi dan menimbulkan efek samping ketika nilai dibandingkan.
Contohnya, string primitif "John" dan objek new String("John") tidak dianggap sama ketika dibandingkan menggunakan ===, karena keduanya memiliki tipe yang berbeda.
Dua objek string yang dibuat secara terpisah juga tidak dianggap sama ketika dibandingkan, meskipun isi teksnya sama.

### Menghindari Penggunaan eval() (Avoid Using eval())
Fungsi eval() digunakan untuk menjalankan teks sebagai kode JavaScript. W3Schools menjelaskan bahwa dalam hampir semua kasus, penggunaan fungsi ini sebenarnya tidak diperlukan.
Penggunaan eval() perlu dihindari karena fungsi tersebut memungkinkan teks dijalankan sebagai kode secara langsung. Hal ini dapat menimbulkan masalah keamanan, terutama apabila teks yang diproses berasal dari sumber yang tidak tepercaya.
Oleh karena itu, programmer disarankan menggunakan cara lain yang lebih sesuai daripada menjalankan teks sebagai kode menggunakan eval().

## Attribute
- **Global Variables:** Variabel yang dapat diakses dari berbagai bagian program dan penggunaannya perlu diminimalkan.
- **Local Variables:** Variabel yang digunakan dalam fungsi dan dideklarasikan menggunakan var, let, atau const.
- **Declarations on Top:** Kebiasaan menempatkan deklarasi variabel pada bagian awal skrip atau fungsi.
- **Initialize Variables:** Memberikan nilai awal pada variabel ketika dideklarasikan.
- **Re-Declaration:** Deklarasi ulang variabel dengan aturan berbeda pada var, let, dan const.
- **const:** Digunakan untuk mencegah variabel ditetapkan ulang.
- **Primitive Values:** Nilai dasar seperti angka, string, dan boolean.
- **Automatic Type Conversion:** Perubahan tipe data yang dilakukan JavaScript secara otomatis.
- **===:** Operator untuk membandingkan nilai sekaligus tipe data.
- **Default Parameters:** Nilai bawaan yang digunakan ketika argumen fungsi tidak diberikan.
- **default:** Bagian pada switch untuk menangani kondisi yang tidak sesuai dengan case.
- **eval():** Fungsi untuk menjalankan teks sebagai kode JavaScript.

## Example
###  code snipet 1: Menggunakan Variabel Lokal dan Inisialisasi
Contoh ini menunjukkan penggunaan variabel lokal di dalam fungsi serta pemberian nilai awal ketika variabel dideklarasikan.
```
function hitungHarga() {
    let harga = 20000;
    let diskon = 5000;
    let total = harga - diskon;

    console.log(total);
}

hitungHarga();
```
**Output:**
```
15000
```
**Penjelasan:** Variabel harga, diskon, dan total dideklarasikan di dalam fungsi menggunakan let. Ketiga variabel tersebut menjadi variabel lokal. Nilai awal juga diberikan langsung ketika variabel dibuat sehingga tidak memiliki nilai undefined.

###  code snipet 2: Menggunakan const pada Objek dan Array
Contoh berikut memperlihatkan penggunaan const untuk mendeklarasikan objek dan array agar variabel tidak ditetapkan ulang menjadi tipe data lain.
```
const mobil = {
    merek: "Toyota",
    warna: "Putih"
};

const kendaraan = ["Mobil", "Motor", "Sepeda"];

console.log(mobil.merek);
console.log(kendaraan[0]);v
```
**Output:**
```
Toyota
Mobil
```
**Penjelasan:** Variabel mobil menyimpan objek, sedangkan kendaraan menyimpan array. Keduanya menggunakan const sehingga variabel tidak dapat ditetapkan ulang. Namun, isi properti objek maupun elemen array masih dapat diubah.

###  code snipet 3: Menghindari new Object()
Contoh ini menunjukkan penggunaan nilai primitif dan bentuk literal sebagai pengganti konstruktor new.
```
let nama = "John";
let umur = 20;
let aktif = false;

const data = {};
const daftar = [];

console.log(nama);
console.log(umur);
console.log(aktif);
console.log(data);
console.log(daftar);
```
**Output:**
```
John
20
false
{}
[]
```
**Penjelasan:** String, angka, dan boolean dibuat menggunakan nilai primitif secara langsung. Objek dibuat menggunakan {}, sedangkan array dibuat menggunakan []. Penulisan tersebut lebih sederhana daripada menggunakan konstruktor seperti new String(), new Number(), atau new Object().

###  code snipet 4: Memahami Konversi Tipe Data dan Operator ===
Contoh ini menunjukkan bagaimana JavaScript melakukan konversi tipe data otomatis serta perbedaan operator == dan ===.
```
let x = 5 + 7;
console.log(x);

x = 5 + "7";
console.log(x);

console.log(1 == "1");
console.log(1 === "1");
```
**Output:**
```
12
57
true
false
```
**Penjelasan:** Penjumlahan dua angka menghasilkan 12, sedangkan penjumlahan angka dengan string menghasilkan "57" karena terjadi konversi tipe data. Selanjutnya, operator == menghasilkan true karena melakukan konversi sebelum membandingkan. Operator === menghasilkan false karena membandingkan nilai sekaligus tipe datanya.

###  code snipet 5: Menggunakan Default Parameters dan Switch Default
Contoh berikut memperlihatkan penggunaan nilai bawaan pada parameter fungsi dan bagian default untuk menangani kondisi yang tidak sesuai dengan pilihan case.
```
function tambah(a = 1, b = 1) {
    return a + b;
}

console.log(tambah());
console.log(tambah(5, 3));

let hari;

switch (8) {
    case 1:
        hari = "Senin";
        break;
    case 2:
        hari = "Selasa";
        break;
    default:
        hari = "Tidak diketahui";
}

console.log(hari);
```
**Output:**
```
2
8
Tidak diketahui
```
**Penjelasan:** Fungsi tambah() memiliki parameter a dan b dengan nilai bawaan 1. Ketika fungsi dipanggil tanpa argumen, hasilnya adalah 2. Ketika diberikan argumen 5 dan 3, hasilnya menjadi 8. Pada bagian switch, nilai 8 tidak sesuai dengan pilihan case sehingga program menjalankan bagian default dan menampilkan "Tidak diketahui".

## Security and Privacy
Penggunaan praktik terbaik JavaScript dapat membantu mengurangi kesalahan dalam program dan menjaga pengelolaan kode tetap teratur. Salah satu hal yang perlu diperhatikan adalah menghindari penggunaan variabel global secara berlebihan karena variabel dan fungsi global dapat tertimpa oleh skrip lain.
Selain itu, penggunaan eval() perlu dihindari karena fungsi tersebut dapat menjalankan teks sebagai kode JavaScript. Hal ini dapat menimbulkan risiko keamanan apabila teks berasal dari sumber yang tidak tepercaya.

## Technical Summary
JavaScript Best Practices membahas kebiasaan yang disarankan dalam penulisan kode JavaScript agar lebih terstruktur, mudah dibaca, dan mengurangi kesalahan.
Materinya meliputi penggunaan variabel lokal, penempatan deklarasi di bagian atas, inisialisasi variabel, aturan deklarasi ulang, penggunaan const pada objek dan array, serta menghindari konstruktor new yang tidak diperlukan.
Selain itu, programmer perlu memperhatikan konversi tipe data otomatis, menggunakan operator ===, memberikan nilai default pada parameter fungsi, menambahkan bagian default pada switch, menggunakan tipe data primitif, dan menghindari penggunaan eval().

## Spesifications
| Spesifikasi | Keterangan |
|---|---|
| Bahasa pemrograman | JavaScript |
| Nama materi | JavaScript Best Practices |
| Pengelolaan variabel | Variabel lokal dan global |
| Deklarasi variabel | var, let, dan const |
| Inisialisasi | Memberikan nilai awal pada variabel |
| Objek dan array | Menggunakan const, {}, dan [] |
| Tipe data | Memperhatikan konversi otomatis |
| Operator perbandingan | == dan === |
| Parameter fungsi | Default parameters |
| Percabangan | switch dan default |
| Keamanan | Menghindari penggunaan eval() |

## Compability
| Teknologi/Fitur | Dukungan atau Hubungan |
|---|---|
| var | Mendukung deklarasi ulang variabel. |
| let | Tidak dapat dideklarasikan ulang dalam cakupan yang sama. |
| const | Digunakan untuk variabel yang tidak ditetapkan ulang. |
| === | Membandingkan nilai dan tipe data. |
| Default Parameters | Didukung sejak ECMAScript 2015 (ES6). |
| switch | Dapat menggunakan bagian default untuk kondisi alternatif. |
| Primitive Values| Digunakan untuk menyimpan nilai dasar seperti angka, string, dan boolean. |

## Reference
- W3Schools. (n.d.). JavaScript best practices. https://www.w3schools.com/js/js_best_practices.asp
