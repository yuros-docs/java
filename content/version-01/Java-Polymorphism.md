---
date:  2026-12-24T09:00:00+07:00
title: "Java Polymorphism"
group: "Java"
sorts: 3
terms: "programing"
owner: Nabila Zahra
description: "Dokumentasi mengenai konsep Polymorphism (banyak bentuk) dalam bahasa pemrograman Java beserta contoh kode."
---

## General

**Polymorphism** (polimorfisme) berarti banyak bentuk, dan konsep ini terjadi ketika beberapa *class* saling berhubungan melalui *inheritance* atau pewarisan. *Inheritance* membuat sebuah *subclass* mewarisi atribut dan *method* dari *superclass* menggunakan kata kunci `extends`. Polymorphism kemudian memanfaatkan *method* warisan tersebut untuk perilaku yang berbeda, sehingga satu perintah yang sama bisa menghasilkan tindakan yang berbeda. Caranya adalah dengan *method overriding*, yaitu *subclass* menulis ulang *method* milik *superclass* sehingga kode dapat digunakan kembali (*reusability*) dan *class* baru tidak perlu dibuat dari nol.

## Attribute

| Atribut | Deskripsi |
| :--- | :--- |
| **Inheritance (`extends`)** | Mekanisme pewarisan atribut dan *method* dari *superclass* ke *subclass*. |
| **Superclass** | *Class* induk yang atribut dan *method*-nya diwariskan kepada *subclass*. |
| **Subclass** | *Class* anak yang mewarisi anggota dari *superclass* dan dapat memodifikasi perilakunya. |
| **Method Overriding (`@Override`)** | Menulis ulang *method* milik *superclass* di dalam *subclass* dengan perilaku yang berbeda. |
| **Reusability** | Kemampuan menggunakan kembali kode yang sudah ada tanpa harus membuat *class* baru dari nol. |

## Example

Berikut adalah contoh implementasi kode untuk **Java Polymorphism**.

### code snipet 1

**Suara Hewan** — Satu tipe referensi `Hewan` dapat menghasilkan output berbeda tergantung objek *subclass*-nya.

```java
class Hewan {
    void bersuara() {
        System.out.println("Hewan bersuara");
    }
}

class Kucing extends Hewan {
    @Override
    void bersuara() {
        System.out.println("Miaw");
    }
}

class Sapi extends Hewan {
    @Override
    void bersuara() {
        System.out.println("Moo");
    }
}

public class Main {
    public static void main(String[] args) {
        Hewan a = new Kucing();
        Hewan b = new Sapi();
        a.bersuara();
        b.bersuara();
    }
}
```

### code snipet 2

**Luas Bangun Datar** — Penggunaan polymorphism di dalam *array* untuk menghitung luas berbagai bentuk bangun.

```java
class Bangun {
    double luas() {
        return 0;
    }
}

class Persegi extends Bangun {
    @Override
    double luas() {
        return 5 * 5;
    }
}

class Segitiga extends Bangun {
    @Override
    double luas() {
        return 0.5 * 6 * 4;
    }
}

public class Main {
    public static void main(String[] args) {
        Bangun[] daftar = { new Persegi(), new Segitiga() };
        for (Bangun x : daftar) {
            System.out.println(x.luas());
        }
    }
}
```

### code snipet 3

**Gaji Karyawan** — *Subclass* `Manajer` melakukan *override* pada *method* `gaji()` dengan menambahkan tunjangan dari gaji dasar induknya.

```java
class Karyawan {
    int gaji() {
        return 5000000;
    }
}

class Manajer extends Karyawan {
    @Override
    int gaji() {
        return super.gaji() + 3000000;
    }
}

public class Main {
    public static void main(String[] args) {
        Karyawan staf = new Karyawan();
        Karyawan bos = new Manajer();
        System.out.println("Staf: " + staf.gaji());
        System.out.println("Manajer: " + bos.gaji());
    }
}
```

### code snipet 4

**Metode Pembayaran** — Satu *method* `proses(Pembayaran p)` dapat menangani berbagai jenis pembayaran secara fleksibel.

```java
class Pembayaran {
    void bayar(int jumlah) {
        System.out.println("Membayar " + jumlah);
    }
}

class Tunai extends Pembayaran {
    @Override
    void bayar(int jumlah) {
        System.out.println("Bayar tunai Rp" + jumlah);
    }
}

class QRIS extends Pembayaran {
    @Override
    void bayar(int jumlah) {
        System.out.println("Bayar via QRIS Rp" + jumlah);
    }
}

public class Main {
    static void proses(Pembayaran p) {
        p.bayar(25000);
    }

    public static void main(String[] args) {
        proses(new Tunai());
        proses(new QRIS());
    }
}
```

### code snipet 5

**Kendaraan** — Satu variabel referensi `Kendaraan` dapat berganti menunjuk objek `Mobil` lalu `Motor`.

```java
class Kendaraan {
    void jalan() {
        System.out.println("Kendaraan berjalan");
    }
}

class Mobil extends Kendaraan {
    @Override
    void jalan() {
        System.out.println("Mobil melaju dengan 4 roda");
    }
}

class Motor extends Kendaraan {
    @Override
    void jalan() {
        System.out.println("Motor melaju dengan 2 roda");
    }
}

public class Main {
    public static void main(String[] args) {
        Kendaraan k = new Mobil();
        k.jalan();
        k = new Motor();
        k.jalan();
    }
}
```

## Security and Privacy

* **Enkapsulasi & Batasan Akses:** Gunakan *access modifier* (`private`, `protected`, `public`) dengan tepat agar *subclass* tidak mengubah perilaku kritis dari *superclass* secara tidak aman.
* **Validasi Override:** Anotasi `@Override` membantu mencegah kesalahan penulisan nama *method* saat kompilasi sehingga menghindari *bug* logika akibat perilaku yang tidak sesuai.

## Technical Summary

* **Prinsip Utama:** Satu perintah atau antarmuka yang sama (`superclass`) dapat menghasilkan perilaku berbeda sesuai objek aktualnya (`subclass`).
* **Mekanisme:** Dicapai melalui pewarisan (`extends`) dan penulisan ulang *method* (*method overriding*).
* **Manfaat:** Meningkatkan fleksibilitas kode, keterbacaan, serta *reusability* tanpa duplikasi *class*.

## Spesifications

* **Bahasa Pemrograman:** Java
* **Paradigma:** Berorientasi Objek (*Object-Oriented Programming* / OOP)
* **Kata Kunci Terkait:** `extends`, `@Override`, `super`
* **Tipe Polymorphism:** *Runtime Polymorphism* (*Dynamic Method Dispatch*)

## Compability

| Teknologi / Platform | Dukungan | Keterangan |
| :--- | :--- | :--- |
| **JDK (Java Development Kit)** | Kompatibel Penuh | Dapat dikompilasi dan dijalankan dengan `javac` dan `java`. |
| **IntelliJ IDEA / Eclipse / NetBeans** | Kompatibel Penuh | Mendukung *syntax highlighting*, *debugging*, dan pengecekan `@Override`. |
| **VS Code (Java Extension Pack)** | Kompatibel Penuh | Dapat dijalankan langsung melalui terminal atau *Code Runner*. |
| **Online Java Compiler** | Kompatibel Penuh | Dapat langsung diuji di browser tanpa instalasi lokal. |

## Reference
- W3Schools. (2026). *Java Polymorphism*. [https://www.w3schools.com/java/java_polymorphism.asp](https://www.w3schools.com/java/java_polymorphism.asp)
