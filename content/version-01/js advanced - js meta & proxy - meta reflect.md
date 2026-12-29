---
date: 2026-12-28T11:37:00+07:00
title: "JavaScript Reflect"
group: "JavaScript"
sorts: 10
terms: "programming"
owner: "Firsya Faridah"
description: "Pengenalan objek Reflect untuk operasi tingkat rendah pada objek JavaScript."
---

## General

`Reflect` adalah objek bawaan JavaScript berisi method untuk melakukan operasi dasar pada objek, seperti membaca, mengisi, atau menghapus properti. Fitur ini hadir sejak ES6 (2015) dan dirancang untuk dipakai berpasangan dengan `Proxy`.

### Daftar method

- **`has()`**: mengecek keberadaan properti.
- **`get()`**: membaca nilai properti.
- **`set()`**: mengisi nilai properti.
- **`deleteProperty()`**: menghapus properti.
- **`apply()`**: memanggil fungsi dengan `this` dan daftar argumen tertentu.
- **`construct()`**: membuat objek dari constructor.
- **`defineProperty()`**: menambah atau mengatur properti.
- **`ownKeys()`**: mendaftar semua properti milik objek, termasuk Symbol.
- **`isExtensible()`**: mengecek apakah objek masih bisa diberi properti baru.

Banyak method `Reflect` memberi hasil `true` atau `false` ketika berhasil atau gagal, bukan melempar error. Error tetap muncul jika targetnya bukan objek. `Reflect.defineProperty()` mengembalikan boolean, sedangkan `Object.defineProperty()` mengembalikan objeknya.

### Contoh dari W3Schools (Diadaptasi)

#### Cek, ambil, ubah, dan hapus properti

```javascript
const orang = { nama: "Jan", umur: 40 };
console.log(Reflect.has(orang, "nama"));
console.log(Reflect.get(orang, "umur"));
Reflect.set(orang, "umur", 41);
console.log(orang.umur);
console.log(Reflect.deleteProperty(orang, "nama"));
```

Output:

```text
true
40
41
true
```

Setara dengan operasi `in`, membaca, mengisi, dan `delete`.

#### Memanggil fungsi dan membuat objek

```javascript
function sapa(kata) {
  return kata + ", " + this.nama;
}
console.log(Reflect.apply(sapa, { nama: "Jan" }, ["Halo"]));
const warna = Reflect.construct(Array, ["merah", "hijau", "biru"]);
console.log(warna.join(", "));
```

Output:

```text
Halo, Jan
merah, hijau, biru
```

`apply()` memanggil fungsi, `construct()` bekerja seperti `new`.

#### Mendefinisikan dan mendaftar properti

```javascript
const data = { a: 1, [Symbol("rahasia")]: 2 };
console.log(Reflect.defineProperty(data, "id", { value: 123, writable: false }));
console.log(Reflect.ownKeys(data).map(String).join(", "));
console.log(Reflect.isExtensible(data));
```

Output:

```text
true
a, id, Symbol(rahasia)
true
```

`ownKeys()` juga menampilkan properti bertipe Symbol.

#### Bersama Proxy

```javascript
const target = {};
const proxy = new Proxy(target, {
  set(obj, prop, value) {
    console.log("Mengisi " + prop);
    return Reflect.set(obj, prop, value);
  }
});
proxy.kota = "Oslo";
console.log(target.kota);
```

Output:

```text
Mengisi kota
Oslo
```

Proxy mencegat pengisian, lalu `Reflect.set()` meneruskannya.

## Attribute

- Objek utama: `Reflect`
- Parameter umum: `target`, `property`, `value`, `receiver` (opsional)
- Pasangan: `Proxy`
- Tingkat materi: lanjutan

## Example

### Code snippet 1: Cek stok barang

```javascript
const stok = { buku: 5 };
console.log(Reflect.has(stok, "buku"));
console.log(Reflect.has(stok, "pensil"));
```

Output:

```text
true
false
```

Memastikan barang terdaftar.

### Code snippet 2: Membaca nilai secara dinamis

```javascript
const nilai = { matematika: 90, biologi: 85 };
const mapel = "biologi";
console.log(Reflect.get(nilai, mapel));
```

Output:

```text
85
```

Nama properti bisa berasal dari variabel.

### Code snippet 3: Objek yang dibekukan

```javascript
const pengaturan = Object.freeze({ tema: "terang" });
console.log(Reflect.set(pengaturan, "tema", "gelap"));
console.log(pengaturan.tema);
```

Output:

```text
false
terang
```

`set()` mengembalikan `false` saat gagal.

### Code snippet 4: Validasi dengan Proxy

```javascript
const akun = new Proxy({ saldo: 0 }, {
  set(obj, prop, value) {
    if (value < 0) return false;
    return Reflect.set(obj, prop, value);
  }
});
console.log(Reflect.set(akun, "saldo", -100));
console.log(Reflect.set(akun, "saldo", 5000));
console.log(akun.saldo);
```

Output:

```text
false
true
5000
```

Saldo negatif ditolak.

### Code snippet 5: Mencari nilai terbesar dengan apply

```javascript
const angka = [4, 9, 2];
console.log(Reflect.apply(Math.max, null, angka));
```

Output:

```text
9
```

Isi array dikirim sebagai argumen ke `Math.max`, yang mengembalikan nilai terbesar.

## Security and Privacy

Jika nama properti berasal dari masukan pengguna, batasi dengan daftar yang diizinkan agar properti sensitif tidak bisa dibaca atau diubah.

## Technical Summary

- `Reflect` bukan constructor, jadi tidak dipakai dengan `new`.
- Cocok dipakai di dalam *trap* milik `Proxy`.

## Spesifications

Bagian dari standar ECMAScript sejak ES2015.

## Compability

| Lingkungan | Versi minimum |
|---|---|
| Chrome | 49 |
| Edge | 12 |
| Firefox | 42 |
| Safari | 10 |
| Node.js | 6.0 |
| Internet Explorer | Tidak didukung |

## Reference

- W3Schools. (n.d.). *JavaScript Reflect*. https://www.w3schools.com/js/js_meta_reflect.asp
