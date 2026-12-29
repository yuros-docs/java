---
date: 2026-12-23T09:00:00+07:00
title: "Java Classes and Objects"
group: "Java"
sorts: 27
terms: "programing"
owner: Shanaya Maudy Ayunda
description: "Memahami class, object, dan cara membuat serta menggunakannya pada Java."
---

## General

Class dan object merupakan bagian utama dalam pemrograman Java. Class adalah cetakan atau rancangan yang mendefinisikan atribut dan method. Object adalah hasil nyata dari class yang dibuat ketika program berjalan. Misalnya, `Buku` dapat menjadi class, sedangkan buku berjudul “Laskar Pelangi” adalah salah satu object dari class tersebut.

Class dibuat menggunakan kata kunci `class`. Untuk membuat object, Java menggunakan kata kunci `new`, kemudian object dapat mengakses atribut dan method dengan tanda titik (`.`). Dari satu class, kita dapat membuat banyak object. Setiap object memiliki nilai atribut masing-masing.

Dalam proyek Java, class dapat dipisahkan ke beberapa file agar kode lebih rapi. Jika sebuah class dibuat sebagai `public`, nama file Java harus sama dengan nama class tersebut.

## Attribute

- `class`: mendeklarasikan class.
- `new`: membuat object.
- `.`: mengakses atribut atau method milik object.
- `main()`: method utama yang menjadi titik awal program.
- Constructor: bagian khusus yang dipanggil saat object dibuat.

## Example

### 1. Membuat Class dan Object

Contoh membuat class `Buku`, lalu membuat object dari class tersebut.

**Source Code**

```java
public class Main {
    static class Buku {
        String judul = "Laskar Pelangi";
    }

    public static void main(String[] args) {
        Buku bukuSaya = new Buku();
        System.out.println(bukuSaya.judul);
    }
}
```

**Output / Hasil:**

```text
Laskar Pelangi
```

**Penjelasan:** `Buku` adalah class, sedangkan `bukuSaya` adalah object. Kata kunci `new` digunakan untuk membuat object.
### 2. Membuat Dua Object dari Satu Class

Dua object dibuat dari class `Mahasiswa`, tetapi memiliki nilai nama yang berbeda.

**Source Code**

```java
public class Main {
    static class Mahasiswa {
        String nama;
    }

    public static void main(String[] args) {
        Mahasiswa mhs1 = new Mahasiswa();
        Mahasiswa mhs2 = new Mahasiswa();

        mhs1.nama = "Andi";
        mhs2.nama = "Siti";

        System.out.println(mhs1.nama);
        System.out.println(mhs2.nama);
    }
}
```

**Output / Hasil:**

```text
Andi
Siti
```

**Penjelasan:** Kedua object berasal dari class yang sama. Namun, nilai atribut `nama` pada setiap object dapat berbeda.
### 3. Membuat Object dengan Constructor

Constructor digunakan untuk memberikan nilai awal saat object dibuat.

**Source Code**

```java
public class Main {
    static class Buku {
        String judul;

        Buku(String namaBuku) {
            judul = namaBuku;
        }
    }

    public static void main(String[] args) {
        Buku buku = new Buku("Bumi");
        System.out.println(buku.judul);
    }
}
```

**Output / Hasil:**

```text
Bumi
```

**Penjelasan:** Constructor `Buku(String namaBuku)` dipanggil ketika `new Buku("Bumi")` dijalankan. Nilai yang dikirim menjadi nilai awal atribut `judul`.
### 4. Mengakses Method dari Object

Object dapat digunakan untuk memanggil method yang ada di dalam class.

**Source Code**

```java
public class Main {
    static class Perpustakaan {
        void buka() {
            System.out.println("Perpustakaan sudah buka");
        }
    }

    public static void main(String[] args) {
        Perpustakaan perpus = new Perpustakaan();
        perpus.buka();
    }
}
```

**Output / Hasil:**

```text
Perpustakaan sudah buka
```

**Penjelasan:** `perpus` adalah object dari class `Perpustakaan`. Method `buka()` dipanggil menggunakan nama object, tanda titik, nama method, dan tanda kurung.
### 5. Menggunakan Dua Class

Class untuk menyimpan data dipisahkan dari class yang menjalankan program.

**Source Code**

```java
// Simpan sebagai Main.java
class Anggota {
    String nama = "Rani";
}

public class Main {
    public static void main(String[] args) {
        Anggota anggota = new Anggota();
        System.out.println(anggota.nama);
    }
}
```

**Output / Hasil:**

```text
Rani
```

**Penjelasan:** Class `Anggota` menyimpan atribut nama. Class `Main` membuat object Anggota dan menampilkan nilainya. Dalam contoh ini kedua class berada dalam satu file; pada proyek lebih besar, class dapat dipisah ke file masing-masing.

## Security and Privacy

Atribut dapat menyimpan berbagai informasi, termasuk data pengguna. Jika atribut dibuat `public`, data tersebut bisa diakses dari luar class sesuai aturan akses Java. Oleh karena itu, atribut yang berisi data penting sebaiknya menggunakan access modifier yang sesuai, misalnya `private`, agar tidak dapat diakses secara langsung dari luar class.

## Technical Summary

Atribut merupakan variabel yang terdapat di dalam class dan digunakan untuk menyimpan data object. Atribut dapat menggunakan berbagai tipe data, seperti `String`, `int`, `double`, dan `boolean`.

## Spesifications

| Aspek | Keterangan |
| --- | --- |
| Teknologi | Java |
| Konsep | Class dan Object |
| Fungsi Class | Menjadi cetakan atau rancangan untuk membuat object. |
| Fungsi Object | Menjadi hasil nyata dari class yang dibuat saat program berjalan. |
| Kata kunci Class | `class` |
| Kata kunci Object | `new` |
| Atribut | Menyimpan data atau informasi yang dimiliki object. |
| Method | Menentukan tindakan atau fungsi yang dapat dilakukan object. |
| Constructor | Memberikan nilai awal ketika object dibuat. |
| Access Modifier | Mengatur hak akses terhadap class, atribut, dan method. |

## Compability

Class dan object merupakan bagian dari konsep OOP (*Object-Oriented Programming*) pada Java. Keduanya dapat digunakan bersama fitur Java lainnya untuk membuat program yang lebih terstruktur.

| Fitur Java | Hubungan dengan Class dan Object |
| --- | --- |
| Attribute | Digunakan untuk menyimpan data atau karakteristik yang dimiliki object. |
| Method | Digunakan untuk menentukan tindakan yang dapat dilakukan oleh object. |
| Constructor | Digunakan untuk memberikan nilai awal saat object dibuat. |
| Inheritance | Memungkinkan suatu class mewarisi atribut dan method dari class lain. |
| Access Modifier | Mengatur hak akses terhadap class, atribut, dan method. |
| Main Method | Digunakan sebagai titik awal program untuk membuat dan menggunakan object. |

## Reference

W3Schools Online Web Tutorials. (n.d.). W3Schools. Retrieved 27 December 2026, from https://www.w3schools.com/java/java_classes.asp


