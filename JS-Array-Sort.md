| **date**        | 2026-12-29 05:05:00 +0700                                                                                                          
|-----------------|----------------------------------------------------------------------------------------------------------|                                                                               
| **title**       | JS Array Sort                                                                                            |
| **group**       | JavaScript Tutorial                                                                                      |
| **sorts**       | 8                                                                                                        |
| **terms**       | programming                                                                                              |
| **owner**       | Kayla Muthmainnah                                                                                        |
| **description** | Translation and Documentation on Array Sorting and Reversal Methods in JavaScript                        |

## General
Metode **'sort()'** mengurutkan elemen-elemen array (sebagai string), sedangkan **'reverse()'** membalik urutan elemen di dalam array. 
Sejak ES2023, tersedia juga **'toSorted()'** dan **'toReversed()'** yang menghasilkan array baru tanpa mengubah array aslinya.

Untuk mengurutkan **angka**, gunakan **fungsi pembanding (*compare function*)** seperti '(a, b) => a - b' karena pengurutan default menganggap 
angka sebagai teks (sehingga '"100"' akan dianggap lebih kecil dari '"25"').

## Attribute

| Metode         | Fungsi / Deskripsi                             | Mengubah Array Asli? |
|--------------- |----------------------------------------------- |----------------------|
| `sort()`       | Mengurutkan array secara alfabetis             | Ya                   |
| `reverse()`    | Membalik urutan elemen array                   | Ya                   |
| `toSorted()`   | Mengurutkan array dan mengembalikan array baru | Tidak                |
| `toReversed()` | Membalik array dan mengembalikan array baru    | Tidak                |

## Example

### code snipet 1

Mengurutkan string secara alfabetis:
```javascript
const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.sort();

### code snipet 2

Membalik urutan elemen array:

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.reverse();

### code snipet 3

Mengurutkan angka dari kecil ke besar (ascending):

const points = [40, 100, 1, 5, 25, 10];
points.sort(function(a, b){return a - b});

### code snipet 4

Mengurutkan angka dari besar ke kecil (descending):

const points = [40, 100, 1, 5, 25, 10];
points.sort(function(a, b){return b - a});

### code snipet 5

Mengurutkan array objek berdasarkan properti year:

const cars = [
  {type:"Volvo", year:2016},
  {type:"Saab", year:2001},
  {type:"BMW", year:2010}
];
cars.sort(function(a, b){return a.year - b.year});

## Security and Privacy
JavaScript mengurutkan array di memori lokal, tanpa komunikasi jaringan.

## Technical Summary
- Compare Function: Jika a - b bernilai negatif, a ditempatkan sebelum b; jika positif, b sebelum a; jika 0, urutan keduanya tetap.

## Spesification
- Bahasa: JavaScript
- Kategori: Array Methods

## Compability

| Teknologi / Browser	    | Status Kompatibilitas | Keterangan            |
|---------------------------|-----------------------|-----------------------|
| sort() & reverse()	    | Kompatibel penuh	    | Didukung semua browser|
| toSorted() & toReversed() | Browser modern        | Fitur ES2023          |

## Reference
W3Schools. (2026). JavaScript Array Sort. W3Schools. https://www.w3schools.com/js/js_array_sort.asp