---
date: 2026-12-27T09:00:00+07:00
title: "Java Math"
group: "Java"
sorts: 12
terms: "programing"
owner: Wafa Azizah
description: "Penjelasan class Math dan contoh penerapannya di Java"
---

## General

Class `Math` berisi method untuk menyelesaikan operasi matematika pada angka.

## Attribute

- `Math.max(x, y)` mencari nilai terbesar.
- `Math.min(x, y)` mencari nilai terkecil.
- `Math.sqrt(x)` menghitung akar kuadrat.
- `Math.abs(x)` menghasilkan nilai mutlak.
- `Math.random()` menghasilkan angka acak dari 0.0 sampai kurang dari 1.0.

## Example

Setiap contoh disimpan dalam file `Main.java`.

### code snipet 1

Mencari nilai terbesar dan terkecil.

```java
public class Main {
  public static void main(String[] args) {
    System.out.println(Math.max(75, 90)); // 90
    System.out.println(Math.min(75, 90)); // 75
  }
}
```

### code snipet 2

Menghitung akar kuadrat dan nilai mutlak.

```java
public class Main {
  public static void main(String[] args) {
    System.out.println(Math.sqrt(81)); // 9.0
    System.out.println(Math.abs(-12)); // 12
  }
}
```

### code snipet 3

Membuat angka acak dari 0 sampai 100.

```java
public class Main {
  public static void main(String[] args) {
    int acak = (int) (Math.random() * 101);
    System.out.println(acak);
  }
}
```

### code snipet 4

Menghitung selisih jarak tanpa menghasilkan angka negatif menggunakan `Math.abs()`.

```java
public class Main {
  public static void main(String[] args) {
    int titikA = 15;
    int titikB = 40;
    int selisih = Math.abs(titikA - titikB);
    System.out.println("Selisih jarak: " + selisih); // 25
  }
}
```

### code snipet 5

Menghitung sisi miring segitiga siku-siku (Teorema Pythagoras) dengan `Math.sqrt()`.

```java
public class Main {
  public static void main(String[] args) {
    double alas = 6;
    double tinggi = 8;
    double sisiMiring = Math.sqrt((alas * alas) + (tinggi * tinggi));
    System.out.println("Sisi miring: " + sisiMiring); // 10.0
  }
}
```

## Security and Privacy

`Math.random()` tidak cocok untuk keperluan keamanan seperti membuat kata sandi atau token. Gunakan `java.security.SecureRandom`.

## Technical Summary

Method pada `Math` bersifat static, sehingga dipanggil langsung tanpa membuat objek. `Math.sqrt()` menghasilkan `double`. Hasil `Math.random()` perlu diubah dengan `(int)` jika ingin bilangan bulat.

## Spesifications

Class `Math` berada di package `java.lang`, sehingga tidak perlu di-import.

## Compability

| Teknologi | Penggunaan |
|---|---|
| JDK | Dikompilasi dan dijalankan langsung |
| W3Schools Try it Yourself | Dicoba lewat browser |
| Kotlin di JVM | Dapat memanggil `java.lang.Math` |

## Reference

- W3Schools. (n.d.-c). *Java math*. https://www.w3schools.com/JAVA/java_math.asp
