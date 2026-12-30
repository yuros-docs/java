---
date: 2026-12-24T09:00:00+07:00
title: "Java Wrapper Classes"
group: "Java"
sorts: 1
terms: "programming"
owner: An Nissa Aulia Hidayat
description: "Wrapper class untuk tipe primitif dan generics untuk kode yang fleksibel"
---

## General

Materi ini membahas Wrapper Classes dan Generics pada Java.

## Attribute

Bahasa dokumen: Indonesia. Tingkat: pemula. Topik: Java Wrapper Classes.

## Example

### Java Wrapper Classes

**Sumber:** https://www.w3schools.com/java/java_wrapper_classes.asp

Wrapper class mengubah tipe data primitif menjadi objek, misalnya int menjadi Integer.

#### Contoh 1 — Membuat Integer

```java
public class Main {
  public static void main(String[] args) {
    Integer angka = 5;
    System.out.println(angka);
  }
}
```

> Penjelasan: Integer adalah wrapper untuk int.

#### Contoh 2 — Unboxing

```java
public class Main {
  public static void main(String[] args) {
    Integer a = 10;
    int b = a;
    System.out.println(b);
  }
}
```

> Penjelasan: Objek diubah kembali menjadi primitif.

#### Contoh 3 — Teks ke angka

```java
public class Main {
  public static void main(String[] args) {
    int n = Integer.parseInt("25");
    System.out.println(n + 5);
  }
}
```

> Penjelasan: parseInt mengubah teks menjadi int.

#### Contoh 4 — Angka ke teks

```java
public class Main {
  public static void main(String[] args) {
    Integer n = 100;
    String s = n.toString();
    System.out.println(s.length());
  }
}
```

> Penjelasan: toString mengubah angka menjadi teks.

#### Contoh 5 — Di ArrayList

```java
import java.util.ArrayList;
public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> list = new ArrayList<>();
    list.add(7);
    System.out.println(list);
  }
}
```

> Penjelasan: Collection membutuhkan wrapper class.

## Security and Privacy

Validasi input sebelum parseInt agar program tidak berhenti karena NumberFormatException.

## Technical Summary

Wrapper membungkus primitif, generics menjaga keamanan tipe.

## Spesifications

JDK dan editor kode.

## Compability

Contoh memakai diamond operator sehingga perlu Java 7 atau lebih baru.

## Reference

- https://www.w3schools.com/java/java_wrapper_classes.asp
- https://www.w3schools.com/java/java_generics.asp
