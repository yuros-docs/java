---
date: 2026-12-28
title: "Java Scope"
group: "Java"
sorts: 23
terms: "Programing"
owner: Alif Aswangga Sasikirana Firas
description: "Dokumentasi cakupan aksesibilitas variabel (Scope) dalam Java meliputi Method Scope, Block Scope, dan Loop Scope."
---

## General
*Scope* (cakupan) dalam bahasa pemrograman Java menentukan wilayah atau area di dalam program tempat suatu variabel dapat diakses dan digunakan. Secara umum, sebuah variabel hanya dapat dikenali di dalam blok kode tempat variabel tersebut dideklarasikan dan tidak dapat dipanggil sebelum baris deklarasinya.

## Attribute
Beberapa jenis cakupan variabel utama dalam modul Java Scope meliputi:<br>
• Method Scope: Variabel yang dideklarasikan langsung di dalam sebuah metode dapat diakses di mana saja di dalam metode tersebut setelah baris deklarasinya.<br>
• Block Scope: Variabel yang dideklarasikan di dalam sepasang kurung kurawal `{ }` hanya berlaku di dalam blok tersebut dan tidak dapat diakses dari luar blok.<br>
• Loop Scope: Variabel yang dideklarasikan di dalam bagian kepala perulangan `for` hanya hidup selama perulangan berlangsung dan otomatis dihapus saat loop selesai.<br>
• Class / Field Scope: Variabel yang dideklarasikan di dalam kelas (di luar metode) dapat diakses oleh seluruh metode di dalam kelas tersebut.<br>

## Example

### Code Snippet 1
```java
// Method Scope: variabel diakses setelah dideklarasikan di dalam metode
public class Main {
  public static void main(String[] args) {
    // Kode di sini belum bisa memakai variabel x
    int x = 100;
    // Kode di sini sudah bisa memakai variabel x
    System.out.println("Nilai x: " + x);
  }
}
```

### Code Snippet 2
```java
// Block Scope: variabel di dalam kurung kurawal { } hanya berlaku di dalam blok itu
public class Main {
  public static void main(String[] args) {
    {
      int rahasia = 42;
      System.out.println("Di dalam blok: " + rahasia);
    }
    // Variabel rahasia sudah tidak dikenali di luar blok ini
  }
}
```

### Code Snippet 3
```java
// Block Scope pada percabangan if
public class Main {
  public static void main(String[] args) {
    int nilai = 85;
    if (nilai >= 75) {
      String status = "Lulus";
      System.out.println("Status: " + status);
    }
    // Variabel status hanya hidup di dalam blok if
  }
}
```

### Code Snippet 4
```java
// Loop Scope: penggunaan ulang nama variabel 'i' pada dua loop berbeda
public class Main {
  public static void main(String[] args) {
    for (int i = 0; i < 3; i++) {
      System.out.println("Loop pertama: " + i);
    }

    for (int i = 0; i < 3; i++) {
      System.out.println("Loop kedua: " + i);
    }
  }
}
```

### Code Snippet 5
```java
// Class Scope (variabel kelas yang dapat diakses oleh metode di dalam kelas)
public class Main {
  static String kampus = "Universitas Indonesia";

  public static void main(String[] args) {
    System.out.println("Nama kampus: " + kampus);
  }
}
```

## Security and Privacy

- **Kebocoran data antar scope**: Hindari mendeklarasikan variabel sensitif (seperti token, password, atau data pribadi) pada *class/global scope* karena dapat diakses atau tertimpa oleh method lain yang tidak semestinya.
- **Variable shadowing**: Mendeklarasikan variabel lokal dengan nama sama seperti variabel *class* (*shadowing*) dapat menyebabkan kesalahan logika saat pengecekan hak akses atau validasi data.
- **Prinsip *least privilege***: Selalu batasi *scope* variabel sekecil mungkin (misalnya di dalam blok `if` atau method tertentu) dan bersihkan nilainya bila tidak lagi digunakan.

## Technical Summary
• Manajemen Memori Otomatis: Variabel lokal di dalam *method* atau *block scope* disimpan pada memori *stack* dan langsung dibersihkan ketika eksekusi keluar dari kurung kurawal penutup `}`.<br>
• Pencegahan Konflik Nama: Pembatasan *loop scope* memungkinkan pengembang menggunakan kembali nama variabel penghitung yang sama (seperti `i` atau `j`) pada perulangan berurutan tanpa memicu galat duplikasi variabel.

## Spesifications
• The Java Language Specification (JLS §6.3 — Scope of a Declaration) — Spesifikasi resmi Oracle yang mengatur wilayah visibilitas deklarasi variabel lokal, parameter, dan *field*.<br>
• JLS §14.4 (Local Variable Declaration Statements) — Menetapkan aturan bahwa variabel lokal tidak boleh dibayangi (*shadowed*) oleh variabel lokal lain di dalam blok bersarang.

## Compability

| Lingkungan / Versi | Dukungan | Keterangan |
| :--- | :---: | :--- |
| Java SE 1.0 – Java 21+ LTS | Didukung Penuh | Aturan *lexical scoping* standar di seluruh versi bahasa Java. |
| OpenJDK / Oracle JDK | Didukung Penuh | Berjalan konsisten pada seluruh implementasi kompiler `javac`. |
| Windows / macOS / Linux | Didukung Penuh | Kompatibel penuh di seluruh sistem operasi. |

## Reference
• Refsnes Data. (2026). Java Scope. W3Schools. w3schools.com<br>
