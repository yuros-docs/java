---
date: 2026-12-27T09:00:00+07:00
title: "Java Booleans"
group: "Java"
sorts: 13
terms: "programming"
owner: Wafa Azizah
description: "Penjelasan tipe data boolean dan contoh penerapannya di Java"
---

## General

Tipe data `boolean` hanya memiliki dua nilai, yaitu `true` atau `false`. Perbandingan seperti `x > y` menghasilkan boolean, sehingga sering dipakai untuk mengambil keputusan. Contoh nyatanya adalah mengecek apakah umur seseorang sudah cukup untuk memilih.

## Attribute

- `boolean` menyimpan nilai `true` atau `false`.
- `==`, `>`, `<`, `>=`, `<=` membandingkan nilai dan menghasilkan boolean.

## Example

Setiap contoh disimpan dalam file `Main.java`.

### code snipet 1

Menyimpan hasil perbandingan dalam boolean.

```java
public class Main {
  public static void main(String[] args) {
    int stok = 3;
    boolean tersedia = stok > 0;
    System.out.println(tersedia); // true
  }
}
```

### code snipet 2

Contoh nyata untuk mengecek denda keterlambatan.

```java
public class Main {
  public static void main(String[] args) {
    int hariTerlambat = 2;

    if (hariTerlambat > 0) {
      System.out.println("Kena denda");
    } else {
      System.out.println("Tidak kena denda");
    }
  }
}
```

### code snipet 3

Contoh nyata untuk mengecek kelayakan umur memilih (voting).

```java
public class Main {
  public static void main(String[] args) {
    int umur = 19;
    int batasUmur = 17;

    if (umur >= batasUmur) {
      System.out.println("Sudah cukup umur untuk memilih");
    } else {
      System.out.println("Belum cukup umur untuk memilih");
    }
  }
}
```

### code snipet 4

Mengecek status kelulusan berdasarkan nilai ujian.

```java
public class Main {
  public static void main(String[] args) {
    int nilaiUjian = 78;
    boolean lulus = nilaiUjian >= 75;
    System.out.println("Apakah lulus? " + lulus); // true
  }
}
```

### code snipet 5

Membandingkan kesamaan dua nilai dengan operator `==`.

```java
public class Main {
  public static void main(String[] args) {
    int pinInput = 1234;
    int pinBenar = 1234;

    if (pinInput == pinBenar) {
      System.out.println("PIN sesuai, akses diterima");
    } else {
      System.out.println("PIN salah, akses ditolak");
    }
  }
}
```

## Security and Privacy

Pastikan kondisi boolean pada validasi akses atau keamanan (seperti pengecekan PIN/password) selalu diuji agar tidak menghasilkan akses yang salah.

## Technical Summary

Ekspresi perbandingan seperti `>`, `<`, `>=`, `<=`, dan `==` akan selalu mengembalikan nilai boolean (`true` atau `false`), yang umumnya digunakan di dalam blok percabangan `if...else`.

## Spesifications

`boolean` merupakan tipe data primitif Java.

## Compability

| Teknologi | Penggunaan |
|---|---|
| JDK | Dikompilasi dan dijalankan langsung |
| W3Schools Try it Yourself | Dicoba lewat browser |

## Reference

- W3Schools. (n.d.-a). *Java boolean examples*. https://www.w3schools.com/java/java_booleans_reallife.asp
- W3Schools. (n.d.-b). *Java booleans*. https://www.w3schools.com/java/java_booleans.asp
