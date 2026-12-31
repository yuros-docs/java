---
date: 2026-12-27T15:55:00+07:00
title: "Java Interface"
group: "Java"
sorts: 1
terms: "programming"
owner: Meta Prihatini Nurdin (1251170092)
description: "Transliterasi dan 5 contoh penggunaan Interface pada bahasa pemrograman Java"
---

## General

*Interface* adalah cara lain di Java untuk mencapai abstraksi penuh. Sederhananya, *interface* berfungsi seperti "kontrak" yang berisi daftar *method* kosong (tanpa isi kode) yang wajib diisi oleh *class* mana pun yang menggunakannya.

Untuk menghubungkan sebuah *class* ke *interface*, kita memakai keyword **`implements`** (bukan `extends`). Satu *class* di Java bisa mengimplementasikan lebih dari satu *interface* sekaligus, yang menjadi solusi karena Java tidak mendukung *multiple inheritance* untuk *class*.

## Attribute

Berikut sintaks dasar *interface* di Java:

- **Membuat Interface:**
```java
interface NamaInterface {
  public void methodSatu();
  public void methodDua();
}
```
- **Menggunakan Interface pada Class:** `class NamaClass implements NamaInterface { ... }`
- **Multiple Interfaces:** `class NamaClass implements InterfaceA, InterfaceB { ... }`

## Example

### code snipet 1

Contoh dasar *interface* `Animal` yang diimplementasikan oleh *class* `Cat`:

```java
interface Animal {
  public void animalSound();
  public void sleep();
}

class Cat implements Animal {
  public void animalSound() {
    System.out.println("Kucing bersuara: meow meow");
  }

  public void sleep() {
    System.out.println("Zzz");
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

Satu *class* yang mengimplementasikan dua *interface* sekaligus (*multiple interfaces*):

```java
interface FirstInterface {
  public void myMethod();
}

interface SecondInterface {
  public void myOtherMethod();
}

class DemoClass implements FirstInterface, SecondInterface {
  public void myMethod() {
    System.out.println("Method dari interface pertama.");
  }

  public void myOtherMethod() {
    System.out.println("Method dari interface kedua.");
  }
}

public class Main {
  public static void main(String[] args) {
    DemoClass myObj = new DemoClass();
    myObj.myMethod();
    myObj.myOtherMethod();
  }
}
```

### code snipet 3

Menggunakan *interface* `Drawable` untuk beberapa bentuk berbeda:

```java
interface Drawable {
  void draw();
}

class Circle implements Drawable {
  public void draw() {
    System.out.println("Menggambar lingkaran");
  }
}

class Square implements Drawable {
  public void draw() {
    System.out.println("Menggambar persegi");
  }
}

public class Main {
  public static void main(String[] args) {
    Drawable d1 = new Circle();
    Drawable d2 = new Square();
    d1.draw();
    d2.draw();
  }
}
```

### code snipet 4

*Interface* dengan properti (secara otomatis bersifat `public static final` / konstanta):

```java
interface Config {
  int MAX_USERS = 100;
  void showLimit();
}

class AppConfig implements Config {
  public void showLimit() {
    System.out.println("Maksimal pengguna: " + MAX_USERS);
  }
}

public class Main {
  public static void main(String[] args) {
    AppConfig cfg = new AppConfig();
    cfg.showLimit();
  }
}
```

### code snipet 5

Memakai *interface* `Calculator` untuk menyatukan kontrak operasi perhitungan:

```java
interface Calculator {
  int add(int a, int b);
}

class SimpleCalc implements Calculator {
  public int add(int a, int b) {
    return a + b;
  }
}

public class Main {
  public static void main(String[] args) {
    Calculator calc = new SimpleCalc();
    System.out.println("Hasil: " + calc.add(10, 15));
  }
}
```

## Security and Privacy

- **Kontrak Akses yang Ketat:** *Interface* membantu memastikan bahwa bagian luar program hanya bisa memanggil *method* yang memang sudah ditentukan dalam kontrak, sehingga detail implementasi di dalam *class* tetap aman dan tersembunyi.
- **Konstanta Tidak Bisa Diubah:** Semua atribut di dalam *interface* otomatis bersifat `final` (konstanta), sehingga nilainya tidak bisa diubah sembarangan oleh *class* lain.

## Technical Summary

- *Interface* tidak bisa diinstansiasi langsung menjadi objek (sama seperti *abstract class*).
- *Class* yang mengimplementasikan *interface* wajib menuliskan isi dari seluruh *method* yang ada di dalam *interface* tersebut (kecuali *class* itu juga `abstract`).
- *Interface* tidak memiliki *constructor*.
- Secara default, *method* di dalam *interface* bersifat `public` dan `abstract`, sedangkan atributnya bersifat `public`, `static`, dan `final`.

## Spesifications

- Kategori: Object-Oriented Programming (OOP) — Abstraction & Multiple Inheritance.
- Bahasa: Java (didukung di semua versi Java modern).
- Keyword terkait: `interface`, `implements`.

## Compability

| Fitur | Java | Dart | TypeScript | PHP |
| :--- | :--- | :--- | :--- | :--- |
| Keyword `interface` | Ya | Tidak (setiap class bisa jadi interface) | Ya | Ya |
| Keyword penghubung | `implements` | `implements` | `implements` | `implements` |
| Bisa multiple interface | Ya | Ya | Ya | Ya |

## Reference

- W3Schools. (2026). *Java Interface*. Diambil 27 Desember 2026, dari https://www.w3schools.com/java/java_interface.asp
