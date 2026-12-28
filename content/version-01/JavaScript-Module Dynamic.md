---
date: 2026-12-27 19:22+07:00
title: "Modules Dynamic"
group: "JS Modules"
sorts: 270
terms: "programing"
owner: Azmia El Fakhira Averus
description: “An explanation of JavaScript Dynamic Modules / Dynamic Import (lazy loading, code splitting, conditional loading, and async/await) based on W3Schools.”
---

## General
**Dynamic Import** (diperkenalkan pada ECMAScript 2020) adalah mekanisme untuk memuat modul JavaScript saat *runtime* menggunakan fungsi `import(module)` yang mengembalikan *Promise*, bukan saat awal program dimulai seperti *static import*. Berbeda dari *static import* yang harus berada di tingkat teratas modul, *dynamic import* dapat dipanggil di dalam fungsi, percabangan kondisi, maupun *event handler*, sehingga mendukung *code splitting*, *lazy loading*, dan *conditional loading* untuk menghemat ukuran muatan awal aplikasi.

## Attribute
| Atribut / Elemen | Deskripsi |
| :--- | :--- |
| **`import(module)`** | Fungsi dinamis yang mengembalikan *Promise* menuju isi modul yang dimuat saat dibutuhkan |
| **Static Import** | Sintaks `import { x } from './mod.js'` yang dievaluasi saat *load time* di level atas modul |
| **Dynamic Import** | Sintaks `const mod = await import('./mod.js')` yang dievaluasi saat dibutuhkan |
| **Top-level `await`** | Memungkinkan penggunaan `await` di luar fungsi bila skrip berjalan sebagai `<script type="module">` |
| **Code Splitting / Lazy Loading** | Pemecahan berkas modul hanya diunduh saat fitur terkait dipakai |

## Example

### code snipet 1
```javascript
// Memuat modul kalkulator pajak saat tombol hitung diklik
async function hitungTotal(harga) {
  const taxMod = await import("./tax-rules.js");
  return taxMod.addPpn(harga);
}
```

### code snipet 2
```javascript
// Pemuatan bersyarat berdasarkan bahasa antarmuka pengguna
const locale = navigator.language.startsWith("id") ? "id" : "en";
const dict = await import(`./i18n/${locale}.js`);
console.log(dict.greeting);
```

### code snipet 3
```javascript
// Menangani kegagalan pemuatan modul dengan try/catch
async function bukaEditor() {
  try {
    const { initEditor } = await import("./rich-editor.js");
    initEditor("#editor");
  } catch (err) {
    console.error("Modul editor gagal dimuat:", err);
  }
}
```

### code snipet 4
```javascript
// Memuat dua modul utilitas secara paralel menggunakan Promise.all
const [formatter, validator] = await Promise.all([
  import("./currency-format.js"),
  import("./sku-validator.js")
]);
console.log(formatter.rupiah(validator.parseHarga("25000")));
```

### code snipet 5
```javascript
// Memuat modul ekspor default secara dinamis untuk fitur ekspor laporan
document.getElementById("btn-export")?.addEventListener("click", async () => {
  const { default: exportCsv } = await import("./csv-exporter.js");
  exportCsv(["kode", "jumlah"]);
});
```

## Security and Privacy
- Argumen jalur pada `import()` harus berupa string atau ekspresi yang me-resolve ke jalur valid; hindari menyusun path langsung dari input mentah pengguna agar tidak membuka celah pemuatan modul tak terduga.
- *Conditional loading* berbasis peran (misalnya modul admin) mengurangi eksposur kode di klien awal, tetapi otorisasi akses tetap wajib ditegakkan di *server*.

## Technical Summary
- `await import()` menjeda eksekusi blok `async` hingga modul selesai diunduh dan dievaluasi, lalu mengembalikan objek namespace berisi ekspor modul.
- Dikombinasikan dengan *bundler* (seperti Webpack atau Rollup), *dynamic import* mendukung optimasi *code splitting*, *tree-shaking*, dan *minification*.

## Spesifications
- Standar: ECMAScript 2020 (`import()` dinamis).
- Konteks eksekusi: fungsi `async` atau `<script type="module">` untuk top-level `await`.

## Compability
- Didukung oleh *browser* modern dan *runtime* JavaScript yang mendukung ES Modules.
- Jalur relatif (`./...`) bergantung pada resolusi modul di lingkungan *browser* atau *bundler* yang dipakai.

## Reference
- W3Schools. (n.d.). JavaScript modules. W3Schools. (https://www.w3schools.com/js/js_modules_dynamic.asp)
