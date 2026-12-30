---
date: 2026-12-23T09:00:00+07:00
title: "Java Object-Oriented Programming (OOP)"
group: "Java"
sorts: 26
terms: "programing"
owner: Shanaya Maudy Ayunda
description: "Mengenal konsep dasar pemrograman berorientasi objek pada Java."
---

## General

OOP (*Object-Oriented Programming*) atau pemrograman berorientasi objek adalah cara menyusun program dengan menggunakan objek. Objek dapat menyimpan data (atribut) sekaligus memiliki tindakan atau perilaku (method). Cara ini berbeda dari pemrograman prosedural yang lebih berfokus pada urutan langkah atau fungsi.

Dalam OOP, class berfungsi sebagai cetakan atau rancangan, sedangkan object adalah hasil nyata yang dibuat dari class. OOP membantu program memiliki struktur yang lebih teratur, kode dapat digunakan kembali, dan lebih mudah dirawat ketika program berkembang.

Beberapa konsep penting OOP adalah encapsulation (membatasi akses langsung ke data), inheritance (pewarisan sifat dari class lain), polymorphism (satu bentuk pemanggilan dapat memiliki perilaku berbeda), abstraction (menampilkan hal penting dan menyembunyikan detail), serta composition (membangun objek dengan menggabungkan objek lain).

## Attribute

- `class`: membuat rancangan objek.
- `new`: membuat objek dari class.
- `private`: membatasi akses atribut atau method dari luar class.
- `extends`: menunjukkan pewarisan dari class lain.
- `abstract`: menandai class atau method abstrak.
- `@Override`: menandai method yang ditulis ulang dari class induk.

## Example

### 1. Encapsulation

Atribut dibuat private dan diakses melalui method getter serta setter.

**Source Code**

```java
public class Main {
    static class Buku {
        private String judul;

        public void setJudul(String judul) {
            this.judul = judul;
        }

        public String getJudul() {
            return judul;
        }
    }

    public static void main(String[] args) {
        Buku buku = new Buku();
        buku.setJudul("Laskar Pelangi");
        System.out.println(buku.getJudul());
    }
}
```

**Output / Hasil:**

```text
Laskar Pelangi
```

**Penjelasan:** Atribut `judul` tidak diakses langsung dari luar class karena bersifat `private`. Nilainya diatur melalui `setJudul()` dan dibaca melalui `getJudul()`.
### 2. Inheritance

Class Anak mewarisi atribut atau method dari class Induk.

**Source Code**

```java
public class Main {
    static class Kendaraan {
        void bergerak() {
            System.out.println("Kendaraan sedang bergerak");
        }
    }

    static class Mobil extends Kendaraan {
    }

    public static void main(String[] args) {
        Mobil mobil = new Mobil();
        mobil.bergerak();
    }
}
```

**Output / Hasil:**

```text
Kendaraan sedang bergerak
```

**Penjelasan:** `Mobil` menggunakan `extends Kendaraan`, sehingga objek mobil dapat memakai method `bergerak()` yang dimiliki class `Kendaraan`.
### 3. Polymorphism

Method yang sama dapat memberikan hasil berbeda pada objek yang berbeda.

**Source Code**

```java
public class Main {
    static class Hewan {
        void suara() {
            System.out.println("Hewan mengeluarkan suara");
        }
    }

    static class Kucing extends Hewan {
        @Override
        void suara() {
            System.out.println("Meong");
        }
    }

    static class Ayam extends Hewan {
        @Override
        void suara() {
            System.out.println("Kukuruyuk");
        }
    }

    public static void main(String[] args) {
        Hewan a = new Kucing();
        Hewan b = new Ayam();
        a.suara();
        b.suara();
    }
}
```

**Output / Hasil:**

```text
Meong
Kukuruyuk
```

**Penjelasan:** Kucing dan Ayam menulis ulang method `suara()`. Walaupun variabelnya bertipe `Hewan`, method yang dijalankan mengikuti jenis objek sebenarnya.
### 4. Abstraction

Class abstrak menetapkan method yang harus dibuat oleh class turunannya.

**Source Code**

```java
public class Main {
    abstract static class Bentuk {
        abstract void gambar();
    }

    static class Lingkaran extends Bentuk {
        @Override
        void gambar() {
            System.out.println("Menggambar lingkaran");
        }
    }

    public static void main(String[] args) {
        Bentuk bentuk = new Lingkaran();
        bentuk.gambar();
    }
}
```

**Output / Hasil:**

```text
Menggambar lingkaran
```

**Penjelasan:** `Bentuk` adalah class abstrak sehingga tidak dibuat objek secara langsung. Class `Lingkaran` wajib memberikan isi untuk method abstrak `gambar()`.
### 5. Composition

Sebuah class dapat memiliki objek dari class lain sebagai bagian dari dirinya.

**Source Code**

```java
public class Main {
    static class Penulis {
        String nama = "Andrea Hirata";
    }

    static class Buku {
        Penulis penulis = new Penulis();

        void tampilkanPenulis() {
            System.out.println(penulis.nama);
        }
    }

    public static void main(String[] args) {
        Buku buku = new Buku();
        buku.tampilkanPenulis();
    }
}
```

**Output / Hasil:**

```text
Andrea Hirata
```

**Penjelasan:** Class `Buku` memiliki objek `Penulis`. Hubungan ini disebut composition sederhana karena objek Buku menggunakan objek Penulis sebagai bagian dari datanya.

## Security and Privacy

Dalam OOP, konsep encapsulation dapat membantu menjaga data agar tidak bisa diakses atau diubah secara langsung dari luar class. Penggunaan access modifier seperti private juga dapat membatasi akses terhadap atribut dan method tertentu. Hal ini membantu mengurangi risiko perubahan data yang tidak sesuai.

## Technical Summary

OOP merupakan konsep pemrograman yang menggunakan class dan object. Konsep seperti encapsulation, inheritance, polymorphism, dan abstraction membantu membuat kode lebih terstruktur serta mudah dikembangkan.

## Spesifications

| Aspek | Keterangan |
| --- | --- |
| Teknologi | Java |
| Konsep | Object-Oriented Programming (OOP) |
| Fungsi | Mengatur program menggunakan class dan object agar kode lebih terstruktur. |
| Konsep utama | Encapsulation, Inheritance, Polymorphism, dan Abstraction. |
| Encapsulation | Membatasi akses langsung terhadap data menggunakan access modifier. |
| Inheritance | Memungkinkan class mewarisi atribut dan method dari class lain. |
| Polymorphism | Memungkinkan method memiliki perilaku berbeda sesuai object yang menggunakannya. |
| Abstraction | Menampilkan bagian penting dan menyembunyikan detail proses tertentu. |
| Composition | Menggabungkan object dari class lain sebagai bagian dari suatu class. |
| Kata kunci terkait | `class`, `new`, `private`, `extends`, dan `abstract`. |

## Compability
Konsep OOP merupakan bagian dari Java dan dapat digunakan bersama fitur Java lainnya. Penerapannya juga dapat ditemukan dalam pengembangan berbagai jenis aplikasi berbasis Java.

| Fitur atau Teknologi | Hubungan dengan OOP |
| --- | --- |
| Class | Menjadi rancangan untuk membuat object dalam OOP. |
| Object | Menjadi bagian utama yang menyimpan data dan memiliki perilaku. |
| Attribute | Digunakan untuk menyimpan data atau informasi pada object. |
| Method | Menentukan tindakan atau perilaku yang dapat dilakukan object. |
| Constructor | Digunakan untuk memberikan nilai awal ketika object dibuat. |
| Java Library | Menyediakan kumpulan class dan fungsi yang dapat digunakan dalam program Java. |
| Java Framework | Membantu pengembangan aplikasi dengan memanfaatkan konsep OOP. |
| Aplikasi Desktop, Web, dan Android | Dapat dikembangkan menggunakan Java dengan menerapkan konsep OOP. |

## Reference

W3Schools Online Web Tutorials. (n.d.). W3Schools. Retrieved 27 December 2026, from https://www.w3schools.com/java/java_oop.asp

