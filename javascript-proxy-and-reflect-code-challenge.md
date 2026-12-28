---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Proxy and Reflect Code Challenge"
group: "JS Meta & Proxy"
sorts: 264
terms: "programing"
owner: Leon Razan Armani
description: "Walkthrough and official solution for the JavaScript Proxy and Reflect code challenge (set trap, Reflect.set, and Reflect.get) accompanied by 5 verified code examples and outputs."
---

## General

Halaman *JavaScript Proxy and Reflect Code Challenge* menguji pemahaman *meta programming* di JavaScript menggunakan objek `Proxy` (untuk mencegat operasi objek melalui *trap*) dan objek bawaan `Reflect` (untuk meneruskan perilaku standar objek secara aman dan konsisten).

### Instruksi Tantangan (Instructions)

Di dalam elemen `<script>`, lengkapi keempat langkah berikut:
1. Bungkus objek `user` ke dalam `new Proxy()` bernama `proxy` yang dilengkapi sebuah *trap* `set`.
2. Di dalam *trap* tersebut, tambahkan nama properti (`property`), nilainya (`value`), serta tag `<br>` ke variabel `text`.
3. Kembalikan `Reflect.set()` untuk menyimpan perubahan ke dalam objek asli `user`.
4. Melalui `proxy`, ubah `name` menjadi `"John"` dan `age` menjadi `41`.

Halaman web harus menampilkan:

```text
name: John
age: 41
user.name is John
```

### Kode Awal (Starter Code)

```html
<!DOCTYPE html>
<html>
<body>

<h2>Proxy and Reflect</h2>
<p id="demo"></p>

<script>
const user = {name: "Jan", age: 40};
let text = "";

// Steps 1-3: a Proxy with a set trap

// Step 4: change two properties through the proxy

document.getElementById("demo").innerHTML = text + "user.name is "
+ Reflect.get(user, "name");
</script>

</body>
</html>
```

### Solusi Resmi (Solution) & Pembahasan

```html
<!DOCTYPE html>
<html>
<body>

<h2>Proxy and Reflect</h2>
<p id="demo"></p>

<script>
const user = {name: "Jan", age: 40};
let text = "";

// Steps 1-3: a Proxy with a set trap
const proxy = new Proxy(user, {
  set(target, property, value) {
    text += property + ": " + value + "<br>";
    return Reflect.set(target, property, value);
  }
});

// Step 4: change two properties through the proxy
proxy.name = "John";
proxy.age = 41;

document.getElementById("demo").innerHTML = text + "user.name is "
+ Reflect.get(user, "name");
</script>

</body>
</html>
```

Ketika `proxy.name = "John"` dan `proxy.age = 41` dijalankan, *trap* `set` mencatat setiap perubahan ke `text` lalu meneruskan penulisan ke objek asli `user` melalui `Reflect.set(target, property, value)` sekaligus mengembalikan boolean `true`. Pemanggilan `Reflect.get(user, "name")` memastikan nilai di objek asli `user` telah berubah menjadi `"John"`.

## Attribute

Ringkasan *trap* `Proxy` dan metode `Reflect` yang berpasangan:

| Trap `Proxy` | Metode `Reflect` Pasangan | Operasi yang Dicegat |
| :--- | :--- | :--- |
| `get(target, prop, receiver)` | `Reflect.get(target, prop, receiver)` | Pembacaan properti (`proxy.prop`) |
| `set(target, prop, val, receiver)` | `Reflect.set(target, prop, val, receiver)` | Penulisan/pengubahan properti (`proxy.prop = val`) |
| `has(target, prop)` | `Reflect.has(target, prop)` | Operator `in` (`"prop" in proxy`) |
| `deleteProperty(target, prop)` | `Reflect.deleteProperty(target, prop)` | Operator `delete` (`delete proxy.prop`) |
| `ownKeys(target)` | `Reflect.ownKeys(target)` | Pengambilan daftar seluruh kunci sendiri (string & Symbol) |

## Example

### code snipet 1

**Validasi Nilai Properti dengan `set` Trap dan `Reflect.set()`**

```javascript
const akun = { nama: "Leon", usia: 20 };

const proxyAkun = new Proxy(akun, {
  set(target, prop, value) {
    if (prop === "usia") {
      if (typeof value !== "number" || value < 0) {
        console.log(`Ditolak: usia "${value}" tidak valid!`);
        return true;
      }
    }
    console.log(`Berhasil ubah ${prop} -> ${value}`);
    return Reflect.set(target, prop, value);
  }
});

proxyAkun.usia = 21;
proxyAkun.usia = -5;
proxyAkun.usia = "dua puluh";
console.log("Objek akun akhir:", akun);
```

Output:
```text
Berhasil ubah usia -> 21
Ditolak: usia "-5" tidak valid!
Ditolak: usia "dua puluh" tidak valid!
Objek akun akhir: { nama: 'Leon', usia: 21 }
```

### code snipet 2

**Nilai Bawaan (*Default Value*) dengan `get` Trap dan `Reflect.get()`**

```javascript
const profil = { nama: "Leon", kota: "Jakarta" };

const proxyProfil = new Proxy(profil, {
  get(target, prop, receiver) {
    if (Reflect.has(target, prop)) {
      return Reflect.get(target, prop, receiver);
    }
    return `(Properti "${String(prop)}" belum diatur)`;
  }
});

console.log("Nama  :", proxyProfil.nama);
console.log("Kota  :", proxyProfil.kota);
console.log("Hobi  :", proxyProfil.hobi);
```

Output:
```text
Nama  : Leon
Kota  : Jakarta
Hobi  : (Properti "hobi" belum diatur)
```

### code snipet 3

**Melindungi Properti Privat Berawalan `_` dengan `get`, `has`, dan `deleteProperty`**

```javascript
const rahasia = {
  username: "leon28",
  _apiKey: "SECRET-9988"
};

const aman = new Proxy(rahasia, {
  get(target, prop, receiver) {
    if (String(prop).startsWith("_")) {
      return "[AKSES DITOLAK]";
    }
    return Reflect.get(target, prop, receiver);
  },
  has(target, prop) {
    if (String(prop).startsWith("_")) return false;
    return Reflect.has(target, prop);
  },
  deleteProperty(target, prop) {
    if (String(prop).startsWith("_")) {
      console.log(`Tidak boleh menghapus properti privat: ${String(prop)}`);
      return false;
    }
    return Reflect.deleteProperty(target, prop);
  }
});

console.log("username         :", aman.username);
console.log("_apiKey          :", aman._apiKey);
console.log('"_apiKey" in aman:', "_apiKey" in aman);
console.log("Hapus _apiKey    :", delete aman._apiKey);
```

Output:
```text
username         : leon28
_apiKey          : [AKSES DITOLAK]
"_apiKey" in aman: false
Tidak boleh menghapus properti privat: _apiKey
Hapus _apiKey    : false
```

### code snipet 4

**Pencatatan Aktivitas (*Logging*) Baca dan Ubah Properti**

```javascript
const produk = { nama: "Keyboard", stok: 15 };
const log = [];

const pantau = new Proxy(produk, {
  get(target, prop, receiver) {
    const hasil = Reflect.get(target, prop, receiver);
    log.push(`[BACA] ${String(prop)} = ${hasil}`);
    return hasil;
  },
  set(target, prop, value, receiver) {
    const lama = target[prop];
    const sukses = Reflect.set(target, prop, value, receiver);
    log.push(`[UBAH] ${String(prop)}: ${lama} -> ${value}`);
    return sukses;
  }
});

const stokAwal = pantau.stok;
pantau.stok = stokAwal - 3;

console.log("Riwayat aktivitas:");
log.forEach((baris) => console.log(" ", baris));
console.log("Stok di objek asli:", produk.stok);
```

Output:
```text
Riwayat aktivitas:
  [BACA] stok = 15
  [UBAH] stok: 15 -> 12
Stok di objek asli: 12
```

### code snipet 5

**Operasi Objek Langsung dengan API `Reflect`**

```javascript
const buku = { judul: "Belajar JavaScript", halaman: 320 };

Reflect.set(buku, "penulis", "Tim Pengajar");
console.log("Judul via Reflect.get  :", Reflect.get(buku, "judul"));
console.log("Punya penulis?         :", Reflect.has(buku, "penulis"));
console.log("Semua key (ownKeys)    :", Reflect.ownKeys(buku));

Reflect.deleteProperty(buku, "halaman");
console.log("Setelah hapus halaman  :", Reflect.ownKeys(buku));
```

Output:
```text
Judul via Reflect.get  : Belajar JavaScript
Punya penulis?         : true
Semua key (ownKeys)    : [ 'judul', 'halaman', 'penulis' ]
Setelah hapus halaman  : [ 'judul', 'penulis' ]
```

## Security and Privacy

- **Kontrol akses & *revocable proxy*:** `Proxy` sangat berguna untuk membangun lapisan validasi, pembatasan akses (*membrane*), atau mencabut akses objek sementara menggunakan `Proxy.revocable(target, handler)`.
- **Jangan membocorkan objek target asli:** Jika `Proxy` dipakai untuk menyembunyikan properti sensitif (seperti `_apiKey`), pastikan kode eksternal hanya menerima referensi ke `proxy` dan tidak pernah mendapat akses langsung ke objek `target` aslinya.
- **Kewajiban invarian *trap*:** Jika *trap* `set` mengembalikan nilai *falsy* dalam *strict mode*, JavaScript melempar `TypeError`; pastikan *trap* selalu mengembalikan boolean yang tepat melalui `Reflect.set()`.

## Technical Summary

`Proxy` memungkinkan pencegatan operasi internal objek (seperti `[[Get]]`, `[[Set]]`, `[[HasProperty]]`, `[[Delete]]`) melalui objek `handler` berisi *trap*. `Reflect` menyediakan fungsi statis yang berkorespondensi satu-ke-satu dengan setiap *trap* `Proxy` agar penerusan perilaku bawaan dan pengikatan `receiver` (`this`) berlangsung benar.

## Spesifications

- **Standar:** ECMAScript 2015 (ES6 / ECMA-262, 6th Edition) — Bagian *Reflection: The Reflect Object* dan *Proxy Objects*.

## Compability

| Browser / Runtime | Dukungan `Proxy` & `Reflect` | Keterangan |
| :--- | :--- | :--- |
| Chrome | 49+ | Didukung penuh |
| Edge | 12+ | Didukung penuh |
| Firefox | 18+ (Proxy) / 42+ (Reflect) | Didukung penuh di seluruh versi modern |
| Safari | 10+ | Didukung penuh |
| Opera | 36+ | Didukung penuh |
| Internet Explorer | Tidak didukung | `Proxy` tidak dapat di-polyfill sepenuhnya di IE |
| Node.js | 6.0+ | Didukung penuh |

## Reference

- W3Schools. (n.d.). *JavaScript Proxy and Reflect Code Challenge*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_challenges_meta.asp
