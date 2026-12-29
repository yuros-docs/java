---
date: 2026-12-23T09:00:00+07:00
title: "Java Class Attributes"
group: "Java"
sorts: 28
terms: "programing"
owner: Shanaya Maudy Ayunda
description: "Memahami atribut atau fields pada class Java."
---

## General

Atribut pada Java adalah variabel yang dibuat di dalam class untuk menyimpan informasi atau data dari object. Atribut juga sering disebut *fields*. Contohnya, class `Buku` dapat memiliki atribut `judul`, `penulis`, dan `harga`.

Nilai atribut dapat diakses melalui object menggunakan tanda titik (`.`), selama aturan aksesnya mengizinkan. Nilainya juga dapat diubah dengan memberikan nilai baru. Jika dibuat beberapa object dari class yang sama, setiap object umumnya memiliki nilai atribut masing-masing.

Java juga memiliki kata kunci `final` untuk membuat nilai variabel tidak dapat ditetapkan ulang setelah diberi nilai. Atribut dapat memiliki tipe data berbeda, seperti `String`, `int`, `double`, dan `boolean`.

## Attribute

- `String`: menyimpan teks, misalnya judul buku.
- `int`: menyimpan bilangan bulat, misalnya jumlah halaman.
- `double`: menyimpan bilangan desimal, misalnya harga.
- `boolean`: menyimpan nilai benar atau salah.
- `private` dan `public`: mengatur akses terhadap atribut.
- `final`: mencegah nilai atribut ditetapkan ulang.

## Example

### 1. Mengakses Atribut

Object digunakan untuk membaca nilai atribut dari class.

**Source Code**

```java
public class Main {
    static class Buku {
        String judul = "Bumi";
    }

    public static void main(String[] args) {
        Buku buku = new Buku();
        System.out.println(buku.judul);
    }
}
```

**Output / Hasil:**

```text
Bumi
```

**Penjelasan:** Atribut `judul` dimiliki class `Buku`. Setelah object dibuat, nilainya diakses melalui `buku.judul`.

### 2. Mengubah Nilai Atribut

Nilai atribut dapat diganti setelah object dibuat.

**Source Code**

```java
public class Main {
    static class Buku {
        int harga = 50000;
    }

    public static void main(String[] args) {
        Buku buku = new Buku();
        buku.harga = 65000;
        System.out.println(buku.harga);
    }
}
```

**Output / Hasil:**

```text
65000
```

**Penjelasan:** Nilai awal `harga` adalah 50000. Baris `buku.harga = 65000` mengganti nilai atribut tersebut.

### 3. Menggunakan Banyak Atribut

Satu class dapat memiliki beberapa atribut dengan tipe data berbeda.

**Source Code**

```java
public class Main {
    static class Buku {
        String judul = "Pemrograman Java";
        int halaman = 250;
        double harga = 75000.0;
        boolean tersedia = true;
    }

    public static void main(String[] args) {
        Buku buku = new Buku();
        System.out.println(buku.judul);
        System.out.println(buku.halaman);
        System.out.println(buku.harga);
        System.out.println(buku.tersedia);
    }
}
```

**Output / Hasil:**

```text
Pemrograman Java
250
75000.0
true
```

**Penjelasan:** Class `Buku` mempunyai empat atribut. Tipe data disesuaikan dengan jenis informasi yang disimpan: teks, bilangan bulat, desimal, dan benar/salah.

### 4. Setiap Object Memiliki Nilai Atribut Sendiri

Mengubah atribut pada satu object tidak otomatis mengubah object lain.

**Source Code**

```java
public class Main {
    static class Mahasiswa {
        String nama;
    }

    public static void main(String[] args) {
        Mahasiswa m1 = new Mahasiswa();
        Mahasiswa m2 = new Mahasiswa();

        m1.nama = "Andi";
        m2.nama = "Siti";
        m1.nama = "Budi";

        System.out.println(m1.nama);
        System.out.println(m2.nama);
    }
}
```

**Output / Hasil:**

```text
Budi
Siti
```

**Penjelasan:** `m1` dan `m2` adalah dua object berbeda. Perubahan nama pada `m1` tidak mengubah nilai atribut milik `m2`.
### 5. Menggunakan Atribut final

Atribut `final` tidak dapat diberi nilai ulang setelah diinisialisasi.

**Source Code**

```java
public class Main {
    static class Konstanta {
        final double PI = 3.14159;
    }

    public static void main(String[] args) {
        Konstanta nilai = new Konstanta();
        System.out.println(nilai.PI);
    }
}
```

**Output / Hasil:**

```text
3.14159
```

**Penjelasan:** Atribut `PI` diberi kata kunci `final`, sehingga nilainya tidak dapat ditetapkan ulang. Jika `nilai.PI = 3.14` ditambahkan, program akan menghasilkan error saat kompilasi.

## Security and Privacy

Class dan object tidak secara langsung berkaitan dengan keamanan data. Namun, penggunaan class dapat membantu mengatur data agar lebih terstruktur. Keamanan akses data dapat diatur menggunakan access modifier, seperti private dan public, sesuai kebutuhan program.

## Technical Summary

Class digunakan sebagai rancangan untuk membuat object. Object merupakan hasil dari class yang memiliki atribut dan method. Dari satu class, program dapat membuat beberapa object dengan nilai yang berbeda.

## Spesifications

| Aspek | Keterangan |
| --- | --- |
| Teknologi | Java |
| Konsep | Class Attributes atau Fields |
| Fungsi | Menyimpan data atau informasi yang dimiliki oleh suatu class dan object. |
| Letak atribut | Dideklarasikan di dalam class. |
| Tipe data | `String`, `int`, `double`, dan `boolean`. |
| Access Modifier | `public` dan `private` untuk mengatur hak akses atribut. |
| Kata kunci `final` | Membuat nilai atribut tidak dapat ditetapkan ulang setelah diinisialisasi. |
| Pengaksesan atribut | Dapat dilakukan melalui object menggunakan tanda titik (`.`), sesuai aturan akses. |
| Nilai atribut | Setiap object umumnya memiliki nilai atribut masing-masing. |

## Compability

Atribut merupakan bagian dari class pada Java dan dapat digunakan bersama berbagai fitur lain dalam konsep OOP. Atribut membantu object menyimpan informasi yang dibutuhkan oleh program.

| Fitur Java | Hubungan dengan Class Attributes |
| --- | --- |
| Class | Menjadi tempat untuk mendeklarasikan atribut. |
| Object | Memiliki nilai atribut yang dapat berbeda dari object lainnya. |
| Data Type | Menentukan jenis data yang dapat disimpan oleh atribut, seperti `String`, `int`, `double`, dan `boolean`. |
| Method | Dapat digunakan untuk membaca atau mengubah nilai atribut. |
| Constructor | Dapat memberikan nilai awal pada atribut ketika object dibuat. |
| Access Modifier | Mengatur apakah atribut dapat diakses dari luar class. |
| `final` | Membatasi perubahan nilai atribut setelah diberikan nilai awal. |
| Encapsulation | Membantu melindungi atribut dengan membatasi akses langsung terhadap data. |

## Reference

W3Schools Online Web Tutorials. (n.d.). W3Schools. Retrieved 27 December 2026, https://www.w3schools.com/java/java_class_attributes.asp


