---
date: 2026-12-27T09:00:00+07:00
title: "JavaScript Class Static"
group: "JavaScript"
sorts: "238"
terms: "programing"
owner: "Divania Choirunnisa"
description: "documentation about Static Methods in JavaScript, including code examples."
---

## General
Metode `static` didefinisikan langsung di sebuah class, dan hanya bisa dipanggil melalu class, bukan objek yang dibuat dari class tersebut.  
**Contoh:**
```
class Car {
    constructor(name) {
        this.name = name;
    }
    static hello(){
        return "Hello!!";
    }
}

const myCar = new Car("Ford");

// bisa memanggil 'hello()' di Car Class:
document.getElementById("demo").innerHTML = Car.hello();

// tapi tidak bisa memanggil objek Car:
// document.getElementById("demo").innerHTML = myCar.hello();
// itu akan menyebabkan error.
```
Jika memang ingin menggunakan objek `myCar` di dalam metode static, objek tersebut bisa digunakan sebagai parameter.  
**Contoh:**
```
class Car {
    constructor(name) {
        this.name = name;
    }
    static hello(x) {
        return "Hello " + x.name;
    }
}
const myCar = new Car("Ford");
document.getElementById("demo").innerHTML = Car.hello(myCar);
```

## Attribute
Karakteristik metode `static`:
1. Mendefinisikannya dengan keyword `static` di dalam class.
2. Dipanggil dengan nama class, bukan objek.
3. Objek yang dibuat class, dijadikan parameter.

## Example
Berikut 5 contoh kode metode `static` pada JavaScript.

###  code snipet 1 
```
class Music {
    constructor(tittle) {
        this.tittle = tittle;
    }
    static play() {
        return "Enjoyyy ur musicc!!";
    }
}
const myMusic = new Music("This Town");
document.getElementById("result").innerHTML = Music.play();
```

###  code snipet 2
```
class Music {
    constructor(tittle) {
        this.tittle = tittle;
    }
    static play(song) {
        return "Now playing: " + song.tittle;
    }
}
const myMusic = new Music("My Love by West Life");
document.getElementById("result").innerHTML = Music.play(myMusic);
```
###  code snipet 3
```
class Artist {
    constructor(name) {
        this.name = name;
    }
    static introduce() {
        return "Welcome! Let's get to know us!";
    }
}
const myArtist = new Artist("LNGSHOT");
document.getElementById("result").innerHTML = Artist.introduce();
```

###  code snipet 4
```
class Artist {
    constructor(name) {
        this.name = name;
    }
    static introduce(group) {
        return "Welcome! Let's get to know us!" + group.name;
    }
}
const myArtist = new Artist("LNGSHOT");
document.getElementById("result").innerHTML = Artist.introduce(myArtist);
```

###  code snipet 5
```
class Bias {
    constructor(name) {
        this.name = name;
    }
    static introduce(members) {
        return "Pick your bias in LNGSHOT:" + members.name;
    }
}
const myBias = new Bias("Ohyul, Ryul, Woojin, Louis");
document.getElementById("result").innerHTML = Bias.introduce(myBias);
```

## Security and Privacy
Tidak memiliki dampak keamanan dan privasi secara langsung. Tetapi, penting untuk memperhatikan data yang akan ditampilkan di web.

## Technical Summary
Tidak ada pembahasan di dalam halaman ini.

## Spesifications
Tidak ada spefikasi khusus yang harus dibahas.


## Compability

| Teknologi | Keterangan |
| -------|--------|
| HTML | Digunakan untuk menampilkan hasil metode static di halaman web. |
| DOM | Untuk menampilkan hasil metode static ke elemen HTML dengan getElementById(). |
| Web Browser | Wadah untuk menampilkan halaman web. |

## Reference
- W3Schools. (n.d.) *JavaScript class static*. https://www.w3schools.com/js/js_class_static.asp.
- W3Schools. (n.d.) *JavaScript HTML DOM*. https://www.w3schools.com/js/js_htmldom.asp.



