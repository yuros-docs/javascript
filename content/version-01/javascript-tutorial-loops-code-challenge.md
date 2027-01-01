---
date: 2026-12-27T09:00:00+07:00
title: "JavaScript Loops Code Challenge"
group: "JavaScript"
sorts: 88
terms: "programming"
owner: Pasha Haikal Rabbaani
description: "A challenge on the for loop and the continue keyword in JavaScript."
---

# Code Challenge

## Permasalahan

Tantangan ini menguji pemahamanmu tentang perulangan (`for` loop) dan penggunaan kata kunci `continue` di JavaScript.

Di dalam elemen `<script>`, lengkapi langkah-langkah berikut:
1. Buat perulangan `for` yang menghitung variabel `i` dari **1 sampai 10**.
2. Di dalam perulangan, gunakan `continue` untuk **melewati angka 4**.
3. Tambahkan setiap angka beserta spasi ke dalam variabel `text`.
4. Halaman harus menampilkan: `1 2 3 5 6 7 8 9 10`

```html
<!DOCTYPE html>
<html>
<body>

<h2>Counting to 10</h2>
<p id="demo"></p>

<script>
let text = "";

// Steps 1-3: the loop

// Show the result
document.getElementById("demo").innerHTML = text;
</script>

</body>
</html>
```

## Solusi

```html
<!DOCTYPE html>
<html>
<body>

<h2>Counting to 10</h2>
<p id="demo"></p>

<script>
let text = "";

// Steps 1-3: the loop
for (let i = 1; i <= 10; i++) {
  if (i === 4) {
    continue;
  }
  text += i + " ";
}

// Show the result
document.getElementById("demo").innerHTML = text;
</script>

</body>
</html>
```

## Output

```text
1 2 3 5 6 7 8 9 10
```

## Referensi

- W3Schools. (n.d.). *JavaScript Loops Code Challenge*. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_challenges_loops.asp
