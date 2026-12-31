---
date: 2026-12-29T09:00:00+07:00
title: Java var
group: Java
sorts: 7
terms: programming
owner: Fiona Ardelia Syafa
description: Penjelasan mengenai penggunaan kata kunci var buat nentuin tipe data variable secara otomatis dalam java
---

## General
Kata kunci 'var' diperkenalkan pada java 10. Kata kunci ini bisa bikin java nentuin tipe data variabel secara otomatis berdasarkan nilai yang dikasih saat variabel dibuat.

**Contoh tanpa var**

```java
int angka = 5;
```

**Contoh menggunakan var**

```java
var angka = 5;
```

Kedua kode tersebut memiliki arti yang sama. Java akan mengenali kalo variabel angka punya tipe data int.

java bakal nentuin tipe data brdasarkan nilai awal yang dikasih.

- **myNum** sebagai int.
- **myDouble** sebagai double.
- **myBoolean** sebagai boolean.
- **myChar** sebagai char.
- **myString** sebagai string.

## Attribute

- **var:** kata kunci untuk nentuin tipe data secara otomatis.
- **java 10:** versi java yang memperkenalkan var.
- **compiler:** menentukan tipe data berdasarkan nilai awal.
- **variable:** nyimpen nilai.
- **type inference:** proses penentuan tipe data secara otomatis.

## Example

### Code Snipet 1

**Penggunaan var**

```java
public class Main {
    public static void main(String[] args) {
        var x = 5;
        System.out.println(x);
    }
}
```

### Code Snipet 2

**Berbagai tipe data dengan var**

```java
public class Main {
    public static void main(String[] args) {
        var myNum = 5;
        var myDouble = 9.98;
        var myChar = 'D';
        var myBoolean = true;
        var myString = "Hello";
        System.out.println(myNum);
        System.out.println(myDouble);
        System.out.println(myChar);
        System.out.println(myBoolean);
        System.out.println(myString);
    }
}
```

### Code Snipet 3

```java
public class Main {
    public static void main(String[] args) {
        var nama = "Rina";
        var umur = 20;
        System.out.println("Nama: " + nama);
        System.out.println("Umur: " + umur);
    }
}
```

### Code Snipet 4

```java
public class Main {
    public static void main(String[] args) {
        var harga = 15000.5;
        var jumlah = 2;
        var total = harga * jumlah;
        System.out.println("Total harga: " + total);
    }
}
```

### Code Snipet 5

```java
public class Main {
    public static void main(String[] args) {
        var aktif = true;
        var kelas = 'A';
        System.out.println("Status aktif: " + aktif);
        System.out.println("Kelas: " + kelas);
    }
}
```

## Security and Privacy

penggunaan var ga secara langsung ngasih perlindungan keamanan atau privasi buat si data.

## Specifications

tidak ditemukan.

## Technical Summary

kata kunci var dikenalin pada java 10 dan digunain buat nentuin tipe data variabels secara otomatis berdasarkan nilai awal.

## Compatibility

| No. | Kata kunci var dapat digunakan pada |
|---|---|
| 1. | Java 10 dan versi yang lebih baru. |
| 2. | Java Variables untuk deklarasi variabel lokal. |
| 3. | Java Primitive Data Types. |
| 4. | Java Non-Primitive Data Types. |
| 5. | Java Collections dan objek lokal ketika tipe datanya dapat disimpulkan oleh compiler. |

## Reference

W3Schools. (n.d.). *Java var Keyword*. Retrieved December 27, 2026, from https://www.w3schools.com/java/java_var.asp
