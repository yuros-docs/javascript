---
date: 2026-12-24T09:00:00+07:00
title: "Code Challenge"
group: "JavaScript"
sorts: "153"
terms: "programming"
owner: Divania Choirunnisa
description: "code challeng to practice your understanding about JavaScript Sets"
---
## General
### JavaScript Sets Code Challenge
#### **Challenge: Sets**
Mengecek pemahaman mengenai JavaScript dengan melengkapi tantangan kode singkat di bawah ini.

**Instruksi:**
Di dalam elemen `<script>`, lengkapi langkah-langkah berikut:
1. Buat sebuah set `colors` dari array `["red", "green", "red", "blue"]`.
2. Tambahkan `yellow` ke dalam `colors` dengan metode `add()`.
3. Buat variabel `common` yang berisi warna-warna yang ada pada `colors` dan `warm`, menggunakan metode `intersection()`.
4. Tambahkan setiap nilai `common` dengan menyertakan spasi ke dalam variabel `text` menggunakan perulangan `for...of`.
Halaman harus menampilkan : 4colors. Warm: red yellow

**Kode:**
```html
<!DOCTYPE html>
<html>
<body>

<h2>JavaScript Sets</h2>
<p id="demo"></p>

<script>
const warm = new Set(["red", "yellow", "orange"]);
let text = "";

// Langkah 1: membuat set colors

// Langkah 2: menambahkan warna

//Langkah 3: warna yang ada di kedua set

// Step 4: menampilkan daftar warna yang ada di kedua set

document.getElementById("demo").innerHTML = colors.size + " colors. Warm: " + text;
</script>
</body>
</html>
```

**Solusi:**
```html
<!DOCTYPE html>
<html>
<body>

<h2>JavaScript Sets</h2>
<p id="demo"></p>

<script>
const warm = new Set(["red", "yellow", "orange"]);
let text = "";

// Step 1: create the colors Set
const colors = new Set(["red", "green", "red", "blue"]);

// Step 2: add a color
colors.add("yellow");

// Step 3: the colors in both sets
const common = colors.intersection(warm);

// Step 4: list the common colors
for (const x of common) {
  text += x + " ";
}

document.getElementById("demo").innerHTML = colors.size + " colors. Warm: " + text;
</script>

</body>
</html>
```
## Attribute
Challenge ini digunakan untuk menguji pemahaman JavaScript melalui latihan kode singkat.

## Example
### code snippet 1
**Instruksi:**
Di dalam elemen `<script>`, lengkapi langkah-langkah berikut:  
1. Buat sebuah set `huruf` dari array `["a", "k", "i"]`.
2. Tambahkan `"b"` ke dalam `huruf` dengan metode `add()`.
3. Buat variabel `common` yang berisi huruf yang ada pada `huruf` dan `vokal`, menggunakan metode `intersection()`.
4. Tambahkan setiap nilai `common` dengan menyertakan spasi ke dalam variabel `text` menggunakan perulangan `for...of`.
Halaman harus menampilkan : 4 huruf. vokal a i

```html
<!DOCTYPE html>
<html>
<body>

<h2>JavaScript Sets</h2>
<p id="demo"></p>

<script>
const vokal = new Set(["a", "i"]);
let text = "";

//membuat set Huruf
const huruf = new Set(["a", "k", "i"]);

//menambahkan huruf
huruf.add("b")

//huruf di kedua set
const common = huruf.intersection(vokal);

//menampilkan daftar huruf yang ada di kedua set
for(const x of common){
  text += x + " ";
}

document.getElementById("demo").innerHTML = huruf.size + " huruf. vokal " + text;
</script>

</body>
</html>
```
###  code snippet 2 
**Instruksi:**
 Di dalam elemen `<script>`, lengkapi langkah-langkah berikut:
1. Buat sebuah set `member` dari array `["ryul", "woojin", "louis"]`.
2. Tambahkan `"ohyul"` ke dalam `member` dengan metode `add()`.
3. Buat variabel `common` yang berisi nama member yang ada pada `member` dan `bias`, menggunakan metode `intersection()`.
4. Tambahkan setiap nilai `common` dengan menyertakan spasi ke dalam variabel `text` menggunakan perulangan `for...of`.
Halaman harus menampilkan : 4 member. Bias ohyul

```html
<!DOCTYPE html>
<html>
<body>

<h2>JavaScript Sets</h2>
<p id="demo"></p>

<script>
const bias = new Set(["ohyul"]);
let text = "";

//membuat set Member LNGSHOT
const member = new Set(["ryul", "woojin", "louis"]);

//menambahkan ohyul ke dalam member
member.add("ohyul")

//nama member yang ada di kedua set
const common = member.intersection(bias);

//menampilkan daftar nama member yang ada di kedua set
for(const x of common){
  text += x + " ";
}

document.getElementById("demo").innerHTML = member.size + " member. Bias " + text;
</script>

</body>
</html>
```
###  code snippet 3  
**Instruksi:**
Di dalam elemen `<script>`, lengkapi langkah-langkah berikut:  
1. Buat sebuah set `songs` dari array `["WannaGo", "Saucin", "BeepBeep"]`.
2. Tambahkan `"NeverLetGo"` ke dalam `songs` dengan metode `add()`.
3. Buat variabel `common` yang berisi lagu yang ada pada `songs` dan `favorite`, menggunakan metode `intersection()`.
4. Tambahkan setiap nilai `common` dengan menyertakan spasi ke dalam variabel `text` menggunakan perulangan `for...of`.
Halaman harus menampilkan : 4 songs. favorite NeverLetGo 
 ```html
 <!DOCTYPE html>
<html>
<body>

<h2>JavaScript Sets</h2>
<p id="demo"></p>

<script>
const favorite = new Set(["NeverLetGo"]);
let text = "";

//membuat set songs
const songs = new Set(["WannaGo", "Saucin", "BeepBeep"]);

//menambahkan lagu NeverLetGo ke dalam Songs
songs.add("NeverLetGo")

//lagu di kedua set
const common = songs.intersection(favorite);

//menampilkan daftar lagu yang ada di kedua set
for(const x of common){
  text += x + " ";
}

document.getElementById("demo").innerHTML = songs.size + " songs. favorite " + text;
</script>

</body>
</html>
```
### code snippet 4
**Instruksi:**
Di dalam elemen `<script>`, lengkapi langkah-langkah berikut:  
1. Buat sebuah set `films` dari array `["MeanGirls", "Clueless", "FreakyFriday"]`.
2. Tambahkan `"WildChild"` ke dalam `films` dengan metode `add()`.
3. Buat variabel `common` yang berisi lagu yang ada pada `films` dan `favorite`, menggunakan metode `intersection()`.
4. Tambahkan setiap nilai `common` dengan menyertakan spasi ke dalam variabel `text` menggunakan perulangan `for...of`.
Halaman harus menampilkan : 4 songs. favorite FreakyFriday 
 ```html
<!DOCTYPE html>
<html>
<body>

<h2>JavaScript Sets</h2>
<p id="demo"></p>

<script>
const favorite = new Set(["FreakyFriday"]);
let text = "";

//membuat set films
const films = new Set(["MeanGirls", "Clueless", "FreakyFriday"]);

//menambahkan film WildChild ke dalam Songs
films.add("WildChild")

//film di kedua set
const common = films.intersection(favorite);

//menampilkan daftar film yang ada di kedua set
for(const x of common){
  text += x + " ";
}

document.getElementById("demo").innerHTML = films.size + " films. favorite " + text;
</script>

</body>
</html>
```
###  code snippet 5 
**Instruksi:**
Di dalam elemen `<script>`, lengkapi langkah-langkah berikut:  
1. Buat sebuah set `country` dari array `["Indonesia", "US", "France"]`.
2. Tambahkan `"Edinburgh"` ke dalam `country` dengan metode `add()`.
3. Buat variabel `common` yang berisi lagu yang ada pada `country` dan `dreamCountry`, menggunakan metode `intersection()`.
4. Tambahkan setiap nilai `common` dengan menyertakan spasi ke dalam variabel `text` menggunakan perulangan `for...of`.
Halaman harus menampilkan : 4 country. Dream Country Edinburgh
```html
<!DOCTYPE html>
<html>
<body>

<h2>JavaScript Sets</h2>
<p id="demo"></p>

<script>
const dreamCountry = new Set(["Edinburgh"]);
let text = "";

//membuat set country
const country = new Set(["Indonesia", "US", "France"]);

//menambahkan Edinburgh ke dalam country
country.add("Edinburgh")

//negara di kedua set
const common = country.intersection(dreamCountry);

//menampilkan daftar negara yang ada di kedua set
for(const x of common){
  text += x + " ";
}

document.getElementById("demo").innerHTML = country.size + " country. Dream Country: " + text;
</script>

</body>
</html>
```
## Security and Privacy

Challenge ini tidak memerlukan akses ke data pribadi, akun pengguna, maupun penyimpanan informasi.

## Technical Summary

Challenge ini menggunakan beberapa fitur JavaScript Sets:

- Set: Struktur data yang menyimpan kumpulan nilai unik dan tidak menyimpan duplikasi.
- add(): Metode untuk menambahkan elemen baru ke dalam Set.
- size: Properti untuk mengetahui jumlah elemen unik dalam Set.
- intersection(): Metode untuk memperoleh elemen yang terdapat pada kedua Set.
- for...of: Perulangan untuk mengakses setiap elemen dalam Set.
- innerHTML: Properti untuk menampilkan hasil pengolahan data pada elemen HTML.


## Spesifications
- Bahasa pemrograman: JavaScript.
- Struktur data: Set.
- Metode Set: add() dan intersection().
- Properti Set: size.
- Perulangan: for...of.
- Output ditampilkan melalui elemen HTML dengan atribut id="demo".
- Tidak memerlukan library atau framework tambahan.
## Compability
| **Aspek** | **Kompatibilitas** |
|--------|-----------------------|
| `Set` | Dapat digunakan dengan sintaks dasar JavaScript tanpa library tambahan. |
| `add()` | Dapat digunakan dengan sintaks dasar JavaScript tanpa library tambahan. |
| `size` | Dapat digunakan dengan sintaks dasar JavaScript tanpa library tambahan. |
| `intersection()` | Didukung oleh browser modern yang telah mendukung fitur Set Methods. |
| `for...of` | Dapat digunakan dengan sintaks dasar JavaScript tanpa library tambahan. |
| `innerHTML` | Dapat digunakan untuk menampilkan hasil pada elemen HTML tanpa library tambahan. |

## Reference

- W3Schools. (n.d.). JavaScript Sets Code Challenge. https://www.w3schools.com/js/js_challenges_sets.asp








