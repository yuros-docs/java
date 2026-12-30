---
date: 2026-12-24T09:00:00+07:00
title: "Java For Loop"
group: "Java"
sorts: 17
terms: "programing"
owner: Mohandes Faiz Ezzati
description: "Dokumentasi penggunaan struktur perulangan Java For Loop meliputi For Loop dasar, Nested Loops, For-Each Loop, dan contoh penerapannya."
---

## General
Perulangan `for` dalam bahasa pemrograman Java digunakan ketika jumlah iterasi atau perulangan blok kode sudah diketahui secara pasti. Selain perulangan `for` standar, Java juga mendukung perulangan bersarang (*Nested Loops*) untuk memproses struktur multidimensi serta perulangan `for-each` untuk menelusuri elemen di dalam array atau koleksi secara ringkas.

## Attribute
Beberapa komponen dan variasi utama dalam modul Java For Loop meliputi:<br>
• Statement 1 (Inisialisasi): Dijalankan satu kali sebelum eksekusi blok kode dimulai untuk mendeklarasikan variabel penghitung.<br>
• Statement 2 (Kondisi): Menentukan syarat berjalannya blok kode; perulangan berhenti saat kondisi bernilai `false`.<br>
• Statement 3 (Increment/Decrement): Dijalankan setiap kali blok kode selesai dieksekusi untuk memperbarui nilai penghitung.<br>
• Nested Loops: Perulangan di dalam perulangan (*outer loop* dan *inner loop*), di mana *inner loop* dieksekusi penuh pada setiap satu iterasi *outer loop*.<br>
• For-Each Loop (`for (type variable : arrayname)`): Sintaksis khusus untuk membaca seluruh elemen array secara berurutan tanpa menggunakan indeks.<br>

## Example

###  code snipet 1
```java
public class Main {
  public static void main(String[] args) {
    for (int i = 0; i < 5; i++) {
      System.out.println("For Loop dasar: " + i);
    }
  }
}
```

###  code snipet 2
```java
public class Main {
  public static void main(String[] args) {
    for (int i = 0; i <= 10; i += 2) {
      System.out.println("Bilangan genap: " + i);
    }
  }
}
```

###  code snipet 3
```java
public class Main {
  public static void main(String[] args) {
    for (int i = 1; i <= 2; i++) {
      System.out.println("Outer: " + i);
      for (int j = 1; j <= 3; j++) {
        System.out.println("  Inner: " + j);
      }
    }
  }
}
```

###  code snipet 4
```java
public class Main {
  public static void main(String[] args) {
    String[] daftarBuku = {"Algoritma", "Basis Data", "Struktur Data", "Jaringan"};
    for (String buku : daftarBuku) {
      System.out.println("Buku: " + buku);
    }
  }
}
```

###  code snipet 5
```java
public class Main {
  public static void main(String[] args) {
    int angka = 2;
    for (int i = 1; i <= 5; i++) {
      System.out.println(angka + " x " + i + " = " + (angka * i));
    }
  }
}
```

## Security and Privacy
• Pencegahan Infinite Loop (Denial of Service): Kondisi berhenti (*Statement 2*) dan pembaruan nilai (*Statement 3*) harus dipastikan selalu menuju titik akhir yang valid agar program tidak terjebak dalam perulangan tanpa batas yang menghabiskan memori dan CPU server.<br>
• Validasi Batas Indeks Array: Saat menggunakan `for` loop berbasis indeks untuk mengakses array atau input eksternal, batas kondisi wajib disesuaikan dengan ukuran data (`.length`) guna mencegah pengecualian `ArrayIndexOutOfBoundsException`.

## Technical Summary
• Efisiensi Iterasi Terukur: Penggunaan `for` loop standar memberikan kendali penuh terhadap indeks awal, langkah kenaikan, dan batas akhir iterasi dibandingkan `while` loop.<br>
• Keterbatasan For-Each Loop: Perulangan `for-each` hanya membaca nilai elemen secara berurutan (*read-only* terhadap struktur indeks) sehingga tidak cocok digunakan jika program perlu mengubah isi array berdasarkan nomor indeksnya.

## Spesifications
• The Java Language Specification (JLS §14.14 — The `for` Statement) — Spesifikasi resmi Oracle untuk konstruksi *basic for statement* dan *enhanced for statement* (`for-each`).<br>
• Java Virtual Machine (JVM) Bytecode Specification — Mengatur kompilasi instruksi perulangan menjadi lompatan kondisional yang optimal di tingkat *bytecode*.

## Compability

| Lingkungan / Versi | Dukungan | Keterangan |
| :--- | :---: | :--- |
| Java SE 1.0 – Java 21+ LTS | Didukung Penuh | `for` dan *nested loop* tersedia sejak Java 1.0; `for-each` diperkenalkan sejak Java SE 5.0. |
| OpenJDK / Oracle JDK | Didukung Penuh | Kompatibel penuh di seluruh distribusi JDK modern. |
| Windows / macOS / Linux | Didukung Penuh | Berjalan lintas platform di atas Java Virtual Machine (JVM). |

## Reference
- Refsnes Data. (2026). Java For Loop. W3Schools. w3schools.com
