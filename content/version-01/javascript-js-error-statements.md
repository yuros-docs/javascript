---
date: 2026-12-25T19:00:00+07:00
title: "JavaScript Error Statements"
group: "JavaScript"
sorts: 38
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to handling exceptions in JavaScript using try, catch, finally, and custom throw statements."
---

## General
Pernyataan `try` digunakan untuk menangani error (*exception*) yang mungkin terjadi saat kode dijalankan tanpa menghentikan seluruh program. Pernyataan ini bekerja bersama `catch`, `finally`, dan `throw`.

- **`try`**: Membungkus kode yang berpotensi menimbulkan error.
- **`catch`**: Dijalankan hanya jika terjadi error di blok `try`; menerima objek error dengan properti `name` dan `message`.
- **`finally`**: Selalu dijalankan setelah `try`/`catch`, baik terjadi error maupun tidak; umumnya untuk pembersihan sumber daya.
- **`throw`**: Melempar error kustom; dapat berupa `Error`, `String`, `Number`, `Boolean`, atau `Object`.

## Attribute
Atribut dan komponen dalam penanganan error JavaScript:

- **`try { ... }`**: Blok pemantau kode.
- **`catch (err) { ... }`**: Blok penangkap error dengan parameter objek error.
- **`finally { ... }`**: Blok yang selalu dieksekusi.
- **`throw`**: Kata kunci untuk melempar exception.
- **`Error`**: Konstruktor objek error standar (`new Error("pesan")`).
- **`err.name`**: Nama tipe error (mis. `TypeError`, `SyntaxError`, `Error`).
- **`err.message`**: Pesan deskriptif error.
- **Validasi HTML5**: Atribut `type`, `min`, `max`, `step`, `required` sebagai lapisan validasi bawaan browser.

## Example

###  code snipet 1

```javascript
try {
    const teksRusak = "{nama: 'Budi', umur: 20}";
    const data = JSON.parse(teksRusak);
    console.log(data);
} catch (err) {
    console.log("Gagal membaca konfigurasi: " + err.name);
}
```

Output:

```text
Gagal membaca konfigurasi: SyntaxError
```

###  code snipet 2

```javascript
function hitungDiskon(harga, persen) {
    try {
        return harga - (harga * persen / 100);
    } catch (err) {
        console.log("Terjadi kesalahan: " + err.message);
    }
}

console.log("Harga akhir: " + hitungDiskon(200000, 10));
```

Output:

```text
Harga akhir: 180000
```

###  code snipet 3

```javascript
let statusPrinter = "Siap";

try {
    statusPrinter = "Mencetak";
    console.log("Status: " + statusPrinter);
    throw new Error("Kertas habis di tengah proses.");
} catch (err) {
    console.log("Peringatan: " + err.message);
} finally {
    statusPrinter = "Siap";
    console.log("Status akhir: " + statusPrinter);
}
```

Output:

```text
Status: Mencetak
Peringatan: Kertas habis di tengah proses.
Status akhir: Siap
```

###  code snipet 4

```javascript
function tarikTunai(saldo, jumlah) {
    if (typeof jumlah !== "number") {
        throw "Nominal harus berupa angka.";
    }
    if (jumlah > saldo) {
        throw 402;
    }
    return "Tarik tunai berhasil: Rp" + jumlah;
}

try {
    console.log(tarikTunai(500000, "seratus"));
} catch (err) {
    console.log("Error string: " + err);
}

try {
    console.log(tarikTunai(500000, 700000));
} catch (err) {
    console.log("Error number: " + err);
}
```

Output:

```text
Error string: Nominal harus berupa angka.
Error number: 402
```

###  code snipet 5

```javascript
function kirimPaket(beratKg) {
    let manifestDibuat = false;

    try {
        if (beratKg <= 0) {
            throw new Error("Berat paket tidak valid.");
        }
        if (beratKg > 50) {
            throw new Error("Berat melebihi batas maksimum 50 kg.");
        }
        manifestDibuat = true;
        return "Paket seberat " + beratKg + " kg berhasil dijadwalkan.";
    } catch (err) {
        return "Gagal: " + err.message;
    } finally {
        console.log("Manifest dibuat: " + manifestDibuat);
    }
}

console.log(kirimPaket(0));
console.log(kirimPaket(75));
console.log(kirimPaket(12));
```

Output:

```text
Manifest dibuat: false
Gagal: Berat paket tidak valid.
Manifest dibuat: false
Gagal: Berat melebihi batas maksimum 50 kg.
Manifest dibuat: true
Paket seberat 12 kg berhasil dijadwalkan.
```

## Security and Privacy
- **Kebocoran Informasi Error**: Jangan tampilkan `err.stack` atau pesan internal server ke pengguna akhir; log secara internal saja.
- **Melempar String vs Error**: Sebaiknya selalu melempar instance `new Error()` daripada string/angka mentah agar stack trace tetap terjaga.
- **Pembersihan Sumber Daya**: Gunakan `finally` untuk menutup koneksi atau menghapus data sementara meskipun terjadi error.

## Technical Summary
- Blok `catch` dilewati jika tidak ada error di `try`.
- `finally` akan tetap dijalankan meskipun blok `try` atau `catch` mengandung `return`.
- `throw` menghentikan alur normal dan mencari penangkap terdekat di *call stack*.
- Error yang tidak tertangkap akan menghentikan eksekusi skrip.

## Spesifications
- **Spesifikasi**: ECMAScript Error Handling (`try`, `catch`, `finally`, `throw`).
- **Tipe Error Bawaan**: `Error`, `EvalError`, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError`, `URIError`.
- **Properti Error Standar**: `name`, `message`, `stack` (non-standar namun umum di engine V8/SpiderMonkey).

## Compability

| Fitur | Dukungan | Catatan |
|---|---|---|
| `try...catch...finally` | Semua versi JS (ES3+) | Didukung luas. |
| Optional Catch Binding (`catch {}`) | ES2019+ | Parameter `err` boleh dihilangkan. |
| `Error.cause` | ES2022+ | Menyertakan error asal untuk *error chaining*. |
| `AggregateError` | ES2021+ | Menangani beberapa error sekaligus (mis. `Promise.any`). |
| Validasi HTML5 | Browser modern | Dapat dikombinasikan dengan validasi JS kustom. |

## Reference

- W3Schools. (n.d.). *JavaScript error statements*. W3Schools. https://www.w3schools.com/js/js_errors.asp
