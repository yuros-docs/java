---
date: 2026-12-28T21:22:00+07:00
title: "Java Super Keyword"
group: "Java"
sorts: 3
terms: "programing"
owner: Nabila Zahra
description: "Dokumentasi mengenai penggunaan kata kunci super dalam bahasa pemrograman Java beserta contoh kode."
---

## General

**Super keyword** (`super`) dalam Java digunakan untuk merujuk pada *class* induk (*superclass*) dari sebuah objek. Kata kunci ini berkaitan erat dengan *inheritance* dan *polymorphism*, karena dipakai oleh *subclass* untuk mengakses anggota (atribut, *method*, maupun *constructor*) milik *class* induknya.

## Attribute

| Atribut | Deskripsi |
| :--- | :--- |
| **`super.method()`** | Digunakan untuk memanggil *method* milik *superclass* yang sudah di-*override* di *subclass*. |
| **`super.atribut`** | Digunakan untuk mengakses atribut milik *superclass* ketika *subclass* memiliki atribut bernama sama. |
| **`super()`** | Digunakan untuk memanggil *constructor* tanpa parameter milik *superclass*. |
| **`super(parameter)`** | Digunakan untuk memanggil *constructor* berparameter milik *superclass*. |

## Example

Berikut adalah contoh implementasi kode untuk **Java Super Keyword**.

### code snipet 1

**Memanggil Metode Induk** — Menggunakan `super.bersuara()` agar perilaku asli induk tetap dijalankan sebelum perilaku baru anak.

```java
class Hewan {
    void bersuara() {
        System.out.println("Hewan bersuara");
    }
}

class Kucing extends Hewan {
    @Override
    void bersuara() {
        super.bersuara();
        System.out.println("Miaw");
    }
}

public class Main {
    public static void main(String[] args) {
        new Kucing().bersuara();
    }
}
```

### code snipet 2

**Memanggil Atribut Induk** — Membedakan atribut `kecepatan` milik *class* induk (`super.kecepatan`) dengan milik *class* anak (`kecepatan`).

```java
class Kendaraan {
    int kecepatan = 60;
}

class Mobil extends Kendaraan {
    int kecepatan = 100;

    void tampil() {
        System.out.println("Induk: " + super.kecepatan);
        System.out.println("Anak: " + kecepatan);
    }
}

public class Main {
    public static void main(String[] args) {
        new Mobil().tampil();
    }
}
```

### code snipet 3

**Constructor Tanpa Parameter** — Memanggil *constructor* induk terlebih dahulu menggunakan `super()` sebelum mengeksekusi *constructor* anak.

```java
class Perangkat {
    Perangkat() {
        System.out.println("Perangkat dibuat");
    }
}

class Laptop extends Perangkat {
    Laptop() {
        super();
        System.out.println("Laptop dibuat");
    }
}

public class Main {
    public static void main(String[] args) {
        new Laptop();
    }
}
```

### code snipet 4

**Constructor Dengan Parameter** — Meneruskan nilai parameter `nama` dari *constructor* `Siswa` ke *constructor* `Orang`.

```java
class Orang {
    String nama;

    Orang(String nama) {
        this.nama = nama;
    }
}

class Siswa extends Orang {
    int kelas;

    Siswa(String nama, int kelas) {
        super(nama);
        this.kelas = kelas;
    }
}

public class Main {
    public static void main(String[] args) {
        Siswa s = new Siswa("Mawar", 10);
        System.out.println(s.nama + ", kelas " + s.kelas);
    }
}
```

### code snipet 5

**Menghitung Bonus Gaji** — Memanggil hasil perhitungan `gaji()` dari *class* induk untuk ditambahkan bonus pada *class* `Manajer`.

```java
class Karyawan {
    int gaji() {
        return 5000000;
    }
}

class Manajer extends Karyawan {
    @Override
    int gaji() {
        return super.gaji() + 2000000;
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(new Manajer().gaji());
    }
}
```

## Security and Privacy

* **Integritas Inisialisasi Objek:** Memanggil `super()` pada baris pertama *constructor* memastikan data penting di *superclass* selalu terinisialisasi dengan benar sebelum *subclass* digunakan.
* **Kontrol Akses:** Kata kunci `super` hanya dapat mengakses anggota *superclass* yang tidak bersifat `private`, sehingga kerahasiaan data internal *class* induk tetap terjaga.

## Technical Summary

* **Aturan Pemanggilan Constructor:** Pemanggilan `super()` atau `super(args)` wajib diletakkan pada baris pertama di dalam *constructor* *subclass*.
* **Keterkaitan Konsep:** Bekerja erat dengan *inheritance* (`extends`) dan *method overriding* (`@Override`).
* **Pemisahan Konteks:** Membantu menghindari ambiguitas nama (*shadowing*) antara atribut/method milik *superclass* dan *subclass*.

## Spesifications

* **Bahasa Pemrograman:** Java
* **Paradigma:** Berorientasi Objek (*Object-Oriented Programming* / OOP)
* **Kata Kunci Terkait:** `super`, `this`, `extends`, `@Override`
* **Cakupan Akses:** Atribut, *method*, dan *constructor* pada *immediate superclass*

## Compability

| Teknologi / Platform | Dukungan | Keterangan |
| :--- | :--- | :--- |
| **JDK (Java Development Kit)** | Kompatibel Penuh | Dapat dikompilasi dan dijalankan dengan `javac` dan `java`. |
| **IntelliJ IDEA / Eclipse / NetBeans** | Kompatibel Penuh | Mendukung *syntax highlighting*, *debugging*, dan navigasi `super`. |
| **VS Code (Java Extension Pack)** | Kompatibel Penuh | Dapat dijalankan langsung melalui terminal atau *Code Runner*. |
| **Online Java Compiler** | Kompatibel Penuh | Dapat langsung diuji di browser tanpa instalasi lokal. |

## Reference

- W3Schools. (2026). *Java super Keyword*. [https://www.w3schools.com/java/ref_keyword_super.asp](https://www.w3schools.com/java/ref_keyword_super.asp)
