---
date: 2026-12-28T09:00:00+07:00
title: Java data types characters
group: Java
sorts: 7
terms: programming
owner: Fiona Ardelia Syafa
description: Penjelasan mengenai tipe data karakter dan string dalam java
---

## General
Tipe data char digunakan untuk menyimpan suatu karakter, seperti huruf, angka, atau simbol. Nilai char ditulis menggunakan tanda petik satu.

**Menggunakan Nilai ASCII**

Java juga bisa menggunakan angka yang mewakili karakter berdasarkan code Unicode. Angka 65, 66, dan 67 merupakan contoh nilai yang sesuai dengan karakter A, B, dan C pada ASCII.

Contoh:

```java
char huruf1 = 65;
char huruf2 = 66;
char huruf3 = 67;

System.out.println(huruf1);
System.out.println(huruf2);
System.out.println(huruf3);
```

Hasil keluaran:

```text
A
B
C
```

## Attribute

- **char:** nyimpen satu karakter
- **single quotes:** tanda petik satu buat nilai char
- **ASCII:** standar pengkodean karakter
- **string:** nyimpen kumpulan karakter
- **double quotes:** tanda petik dua buat nilai string

## Example

### Code Snipet 1: Char

```java
public class Main {
    public static void main(String[] args) {
        char myGrade = 'B';
        System.out.println(myGrade);
    }
}
```

### Code Snipet 2: ASCII

```java
public class Main {
    public static void main(String[] args) {
        char myVar1 = 65;
        char myVar2 = 66;
        char myVar3 = 67;

        System.out.println(myVar1);
        System.out.println(myVar2);
        System.out.println(myVar3);
    }
}
```

### Code Snipet 3: String

```java
public class Main {
    public static void main(String[] args) {
        String greeting = "Hello World";
        System.out.println(greeting);
    }
}
```

### Code Snipet 4: Char

```java
public class Main {
    public static void main(String[] args) {
        char kelas = 'A';
        char simbol = '#';

        System.out.println(kelas);
        System.out.println(simbol);
    }
}
```

### Code Snipet 5: String

```java
public class Main {
    public static void main(String[] args) {
        String nama = "Fajar";
        String jurusan = "Informatika";

        System.out.println(nama);
        System.out.println(jurusan);
    }
}
```

## Security and Privacy

Penggunaan char dan string bisa berkaitan dengan data pribadi, kaya nama dan informasi pengguna.

Hal yang biasanya harus diperhatikan:

1. jangan nampilin informasi pribadi tanpa kebutuhan
2. jangan simpan data sandi dalam bentuk teks biasa
3. periksa teks yang dimasukkan pengguna sebelum diproses

## Technical Summary

Char menggunakan tanda petik satu, kalo string pake tanda petik dua.

## Spesifications
tidak ditemukan

## Compatibility

| No. | Char dan String bisa digunakan bareng |
|---|---|
| 1. | Java Variables |
| 2. | Java Operators |
| 3. | Java String Methods |
| 4. | Java Arrays |

## Reference

W3Schools. (n.d.). *Java Characters*. Retrieved December 27, 2026, from https://www.w3schools.com/java/java_data_types_characters.asp
