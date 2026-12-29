---
date: 2026-12-28T23:00:00+07:00
title: "JavaScript Proxy"
group: "JavaScript"
sorts: 266
terms: "Programing"
owner: Nayla Izzati
description: "An introduction to JavaScript Proxy objects, including how to create proxy and control operations on objects."
---

## General
JavaScript Proxy adalah objek yang digunakan untuk membungkus objek lain dan mengontrol operasi yang dilakukan terhadap objek tersebut. Proxy dapat mendeteksi dan mengatur beberapa operasi.

## Attribute
| Atribut | Keterangan |
|---|---|
| ``new Proxy()`` | Digunakan untuk membuat objek Proxy baru. |
| ``target`` | Objek atau fungsi asli yang akan dibungkus oleh Proxy. |
| ``handler`` | Objek yang berisi metode untuk menangani operasi Proxy. |
| ``get`` | Menangani operasi ketika properti objek dibaca. |
| ``set`` | Menangani operasi ketika properti objek diubah. |
| ``deleteProperty`` | Menangani operasi ketika properti objek dihapus. |
| ``has`` | Menangani pemeriksaan keberadaan suatu properti. |
| ``apply`` | Menangani operasi pemanggilan fungsi. |
| ``construct`` | Menangani operasi pembuatan objek. |
| ``Reflect.get()`` | Meneruskan operasi pembacaan properti pada objek. |
| ``Reflect.set()`` | Meneruskan operasi perubahan nilai properti pada objek. |

## Example
###  code snipet 1
    const myObject = {name: "Jan"};
    const proxy = new Proxy(myObject, {
        get(target, prop) {
        return target[prop];
        }
    }

###  code snipet 2
    const user = { name: "Jan", age: 40 };
    const proxy = new Proxy(user, {
        get(target, property) {
            log("Getting: " + property);
            return target[property];
        },
        set(target, property, value) {
            log("Setting: " + property);
            target[property] = value;
            return true;
        }
    });
    proxy.name = "John";
    proxy.age = 42;
    let text1 = proxy.name;
    let text2 = proxy.age;

###  code snipet 3
    const product = {price: 50000};
    const proxy = new Proxy(product, {
        set(target, prop, value) {
            target[prop] = value;
            return true;
        }
    });
    proxy.price = 75000;
    console.log(proxy.price);

###  code snipet 4
    const book = {title: "Laskar Pelangi"};
    const proxy = new Proxy(book, {});
    console.log(proxy.title);

## Security and Privacy
Debugging reference tidak berkaitan dengan keamananan dan privasi secara langsung

## Technical Summary
JavaScript Proxy adalah fitur yang digunakan untuk membukus objek lain dan mengatur operasi yang dilakukan terhadap objek tersebut. Proxy berkerja dengan menggunakan tartet sebagai objek asli dan handler sebagai tempat untuk menentukan cara ioerasi.

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang ditetapkan dalam dokumentasi

## Compability
JavaScript Proxy tidak memiliki kompabilitas dengan teknologi lain
## Reference
W3Schools. (n.d.). JavaScript Proxy. Retrieved 28 December 2026, from https://www.w3schools.com/js/js_meta_proxy.asp
