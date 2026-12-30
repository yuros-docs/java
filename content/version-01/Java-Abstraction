---
date: 2026-12-27T15:44:00+07:00
title: "Java Abstraction"
group: "Java"
sorts: 1
terms: "programming"
owner: Meta Prihatini Nurdin (1251170092)
description: "Transliterasi dan 5 contoh penggunaan Abstract Class dan Abstract Method pada bahasa pemrograman Java"
---

## General

*Abstraction* (abstraksi) adalah proses menyembunyikan detail teknis tertentu dan hanya menampilkan informasi penting ke pengguna. Di Java, abstraksi bisa dicapai menggunakan **`abstract class`** atau **`interface`**.

Keyword `abstract` adalah *non-access modifier* yang dipakai untuk *class* dan *method*. *Abstract class* tidak bisa langsung dibuat objeknya (harus diwariskan dulu ke *subclass*), sedangkan *abstract method* tidak punya isi kode (*body*) karena isinya wajib ditulis di dalam *subclass*.

## Attribute

Berikut sintaks dasar *abstract class* dan *abstract method* di Java:

- **Abstract Class:**
```java
abstract class ClassName {
  // bisa berisi abstract method maupun method biasa
}
```
- **Abstract Method:** `public abstract void namaMethod();` — tidak pakai kurung kurawal `{}` dan hanya boleh ada di dalam *abstract class*.

## Example

### code snipet 1

Contoh dasar `abstract class Animal` dengan `abstract method` `animalSound()` dan method biasa `sleep()`:

```java
abstract class Animal {
  public abstract void animalSound();

  public void sleep() {
    System.out.println("Zzz");
  }
}

class Cat extends Animal {
  public void animalSound() {
    System.out.println("Kucing bersuara: meow meow");
  }
}

public class Main {
  public static void main(String[] args) {
    Cat myCat = new Cat();
    myCat.animalSound();
    myCat.sleep();
  }
}
```

### code snipet 2

Menggunakan *abstract class* `Shape` untuk menghitung luas dari `Rectangle`:

```java
abstract class Shape {
  abstract double area();
}

class Rectangle extends Shape {
  double width = 5;
  double height = 4;

  double area() {
    return width * height;
  }
}

public class Main {
  public static void main(String[] args) {
    Rectangle rect = new Rectangle();
    System.out.println("Luas: " + rect.area());
  }
}
```

### code snipet 3

*Abstract class* yang memiliki *constructor* dan atribut sendiri:

```java
abstract class Vehicle {
  String brand;

  Vehicle(String brand) {
    this.brand = brand;
  }

  abstract void start();
}

class Motorcycle extends Vehicle {
  Motorcycle(String brand) {
    super(brand);
  }

  void start() {
    System.out.println(brand + " dinyalakan dengan starter.");
  }
}

public class Main {
  public static void main(String[] args) {
    Motorcycle m = new Motorcycle("Honda");
    m.start();
  }
}
```

### code snipet 4

Satu *abstract class* diwariskan ke dua *subclass* yang berbeda (`Dog` dan `Bird`):

```java
abstract class Pet {
  abstract void move();
}

class Dog extends Pet {
  void move() {
    System.out.println("Anjing berlari.");
  }
}

class Bird extends Pet {
  void move() {
    System.out.println("Burung terbang.");
  }
}

public class Main {
  public static void main(String[] args) {
    Pet p1 = new Dog();
    Pet p2 = new Bird();
    p1.move();
    p2.move();
  }
}
```

### code snipet 5

Memakai *abstract class* `Payment` untuk memisahkan alur pembayaran tanpa mengekspos detail prosesnya:

```java
abstract class Payment {
  abstract void pay(int amount);
}

class EWallet extends Payment {
  void pay(int amount) {
    System.out.println("Membayar Rp" + amount + " lewat E-Wallet.");
  }
}

public class Main {
  public static void main(String[] args) {
    Payment payment = new EWallet();
    payment.pay(25000);
  }
}
```

## Security and Privacy

- **Menyembunyikan Detail Internal:** Abstraksi membantu membatasi apa yang bisa dilihat dan diakses oleh bagian kode lain atau pengguna, sehingga logika sensitif di balik layar tidak mudah dimodifikasi sembarangan.
- **Kontrak yang Konsisten:** Karena *subclass* wajib mengimplementasikan semua *abstract method*, setiap turunan kelas dijamin punya perilaku wajib yang konsisten (misalnya proses validasi atau autentikasi).

## Technical Summary

- `abstract class` tidak bisa diinstansiasi langsung dengan `new`, harus di-`extends` oleh *subclass*.
- *Abstract class* boleh memiliki gabungan *abstract method* (tanpa *body*) dan *regular method* (dengan *body*).
- Jika sebuah *subclass* tidak mengimplementasikan semua *abstract method* dari *parent*-nya, maka *subclass* tersebut juga harus dideklarasikan sebagai `abstract`.

## Spesifications

- Kategori: Object-Oriented Programming (OOP) — Abstraction.
- Bahasa: Java (didukung di semua versi Java modern).
- Keyword terkait: `abstract`, `extends`, `super`.

## Compability

| Fitur | Java | Dart | C++ | Python |
| :--- | :--- | :--- | :--- | :--- |
| Keyword `abstract class` | Ya | Ya | Tidak (pakai *pure virtual function*) | Ya (pakai modul `abc`) |
| Boleh punya method biasa di dalamnya | Ya | Ya | Ya | Ya |
| Bisa diinstansiasi langsung | Tidak | Tidak | Tidak | Tidak |

## Reference

- W3Schools. (2026). *Java Abstraction*. Diambil 27 Desember 2026, dari https://www.w3schools.com/java/java_abstract.asp
