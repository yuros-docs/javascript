---
date: 2026-12-29T13:07:00+07:00
title: "JavaScript Async Code Challenge"
group: "JavaScript"
sorts: 235
terms: "programming"
owner: Sarah Nabila Ramadhanti
description: "Documentation for JavaScript asynchronous programming challenges covering Promise, setTimeout, async/await, and parallel execution with Promise.all."
---

## General
JavaScript Async Code Challenge menguji pemahaman pemrograman asinkron menggunakan `Promise`, `setTimeout()`, fungsi `async`, dan `await Promise.all()`. Pada skenario tantangan ini, eksekusi tugas paralel seperti menyiapkan `"Pizza"` (300 ms) dan `"Salad"` (100 ms) dikoordinasikan agar hasilnya tampil sebagai `Pizza is ready, Salad is ready`.

## Attribute
Berikut adalah atribut, fungsi, dan parameter utama yang digunakan pada dokumentasi tantangan asinkron ini:
- **`food`**: Parameter string nama hidangan yang diproses di dalam `Promise`
- **`ms`**: Parameter durasi penundaan dalam milidetik untuk `setTimeout()`
- **`resolve()`**: Callback penyelesai `Promise` yang mengembalikan `food + " is ready"`
- **`async`**: Kata kunci deklarasi fungsi asinkron (`serve()`) yang selalu mengembalikan `Promise`
- **`await Promise.all()`**: Operator tunggu untuk menjalankan beberapa `Promise` secara paralel dan menyimpan hasilnya ke variabel (`dishes`)

## Example
Berikut adalah 5 contoh kode terkait pemrograman asinkron JavaScript (`Promise`, `setTimeout`, `async/await`, dan `Promise.all`):

### Code snippet 1
Membuat `Promise` dengan penundaan `setTimeout()`.

```javascript
function prepareDish(food, ms) {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve(`${food} is ready`);
    }, ms);
  });
}
```

### Code snippet 2
Menjalankan dua tugas secara paralel menggunakan `Promise.all()` di dalam fungsi `async`.

```javascript
async function serve() {
  const dishes = await Promise.all([
    prepareDish("Pizza", 300),
    prepareDish("Salad", 100),
  ]);
  console.log(dishes.join(", "));
}
```

### Code snippet 3
Menangani error pada `Promise` menggunakan `try...catch` di dalam `async function`.

```javascript
async function serveSafely() {
  try {
    const result = await prepareDish("Soup", 200);
    console.log(result);
  } catch (error) {
    console.error("Gagal menyiapkan hidangan:", error);
  }
}
```

### Code snippet 4
Menjalankan `Promise` secara berurutan (sekuensial) menggunakan `await`.

```javascript
async function serveSequential() {
  const first = await prepareDish("Bread", 150);
  const second = await prepareDish("Pasta", 250);
  console.log(`${first} | ${second}`);
}
```

### Code snippet 5
Membandingkan hasil `Promise.allSettled()` saat salah satu `Promise` gagal.

```javascript
const tasks = [
  Promise.resolve("Drink is ready"),
  Promise.reject(new Error("Oven offline")),
];

Promise.allSettled(tasks).then((results) => {
  console.log(results.map((r) => r.status));
});
```

## Security and Privacy
Eksekusi asinkron di sisi klien harus memastikan data yang ditampilkan ke DOM tidak memicu *Cross-Site Scripting* (XSS), sehingga penggunaan `textContent` lebih aman daripada `innerHTML`. Kesalahan pada `Promise` yang tidak ditangkap (*unhandled rejection*) dapat membocorkan *stack trace* atau menghentikan alur aplikasi, dan pemanggilan API eksternal (seperti Fetch API) harus membatasi data sensitif serta menerapkan *timeout* / pembatalan yang jelas.

## Technical Summary
`Promise.all()` menjalankan beberapa `Promise` secara bersamaan dan menunggu seluruhnya selesai sebelum mengembalikan array hasil sesuai urutan input, sehingga total waktu tunggu mengikuti durasi terlama (bukan penjumlahan seluruh durasi). Di dalam `async function`, `await` menangguhkan eksekusi fungsi tersebut tanpa memblokir *thread* utama *browser*.

## Spesifications
- **Bahasa**: JavaScript (ECMAScript / ES2017+ `async`/`await`, ES2015 `Promise`)
- **Timer API**: `setTimeout(callback, ms)`
- **Kombinator Promise**: `Promise.all()`, `Promise.allSettled()`, `Promise.race()`
- **Konteks Penempatan**: Elemen HTML `<script>`

## Compability
Berikut adalah kompatibilitas fitur asinkron JavaScript dengan lingkungan dan teknologi terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Browser Modern (Chrome, Edge, Firefox, Safari) | Kompatibel | Mendukung `Promise`, `setTimeout`, `async`/`await`, dan `Promise.all()` |
| Node.js (LTS / Modern) | Kompatibel | Mendukung penuh sintaks `async`/`await` dan combinator `Promise` |
| HTML `<script>` | Kompatibel | Dapat memuat dan menjalankan kode asinkron langsung di halaman web |
| Runtime JavaScript Sangat Lama (Pra-ES6) | Tidak Kompatibel Langsung | Memerlukan *polyfill* atau *transpiler* untuk `Promise` dan `async`/`await` |

## Reference
- W3Schools. (n.d.). JavaScript Async Code Challenge. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_challenges_async.asp
- MDN Web Docs. (n.d.). async function. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function
