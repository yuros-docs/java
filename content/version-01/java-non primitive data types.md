---
date: 2026-12-29T09:00:00+07:00
title: Java non-primitve data types
group: Java
sorts: 7
terms: programming 
owner: Fiona Ardelia Syafa
description: Penjelasan mengenai tipe data non-primitif dalam java
---

## General
Tipe data non primitif disebut sebagai reference types. Tipe data ini digunakan untuk merujuk ke objeak didalam program.

**Contoh tipe data non primitif:**

- **String:** digunakan untuk menyimpan kumpulan karakter ataau teks.

  **Contoh kode nya**

  ```java
  String nama = "Budi";
  System.out.println(nama);
  ```

- **Array:** digunakan untuk nyimpen beberapa nilai dengan tipe data yang sama dalam satu variabel.

  **Contoh kode nya**

  ```java
  int[] angka = {10, 20, 30};
  System.out.println(angka[0]);
  ```

  **Hasil outputnya:**

  ```text
  10
  ```

- **Class:** merupakan rancangan yang digunakan untuk membuat objek.

  **Contoh kode nya**

  ```java
  class Mahasiswa {
      String nama = "Budi";
      int umur = 20;
  }
  ```

## Attribute

- **non-primitive:** tipe data yang berhubungan dengan objek.
- **reference types:** tipe data yang merujuk ke objek.
- **string:** nyimpen teks.
- **array:** nyimpen kumpulan nilai.
- **class:** rancangan buat bikin objek.
- **object:** hasil pembuatan objek dari sebuah class.
- **null:** menunjukkan kalo referensi ga menunjuk ke objek.

## Example

### Code Snipet 1

**String**

```java
public class Main {
    public static void main(String[] args) {
        String nama = "Andi";
        System.out.println(nama);
    }
}
```

### Code Snipet 2

**Array**

```java
public class Main {
    public static void main(String[] args) {
        int[] angka = {10, 20, 30};
        System.out.println(angka[0]);
        System.out.println(angka[1]);
        System.out.println(angka[2]);
    }
}
```

### Code Snipet 3

**Class**

```java
class Mahasiswa {
    String nama = "Budi";
    int umur = 20;
}

public class Main {
    public static void main(String[] args) {
        Mahasiswa mhs = new Mahasiswa();
        System.out.println(mhs.nama);
        System.out.println(mhs.umur);
    }
}
```

### Code Snipet 4

**Object**

```java
class Buku {
    String judul = "Belajar Java";
}

public class Main {
    public static void main(String[] args) {
        Buku bukuSaya = new Buku();
        System.out.println(bukuSaya.judul);
    }
}
```

### Code Snipet 5

**Nilai null**

```java
public class Main {
    public static void main(String[] args) {
        String nama = null;
        if (nama == null) {
            System.out.println("Nama belum diisi");
        }
    }
}
```

## Security and Privacy

tipe data non-primitif bisa digunakan buat ngelola informasi yang lebih kompleks, jadi harus diliat keamnan data nya.

## Specifications

tidak ditemukan.

## Technical Summary

non-primitive data types disebut juga reference types karena merujuk pada objek.

## Compatibility

| No. | Non-Primitive Data Types dapat digunakan bersama |
|---|---|
| 1. | Java Classes dan Objects. |
| 2. | Java Methods. |
| 3. | Java Arrays. |
| 4. | Java Collections. |
| 5. | Java String Methods. |

## Reference

W3Schools. (n.d.). *Java Non-Primitive Data Types*. Retrieved December 27, 2026, from https://www.w3schools.com/java/java_data_types_non-prim.asp
