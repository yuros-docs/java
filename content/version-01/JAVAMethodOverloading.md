---
date: 2026-12-28
title: "Java Method Overloading"
group: "Java"
sorts: 22
terms: "Programing"
owner: Alif Aswangga Sasikirana Firas
description: "dokumentasi penggunaan Method Overloading di Java untuk mendefinisikan beberapa metode dengan nama sama tetapi parameter berbeda."
---

## General
*Method Overloading* dalam bahasa pemrograman Java adalah fitur yang memungkinkan beberapa metode memiliki nama yang sama di dalam satu kelas, asalkan daftar parameternya berbeda. Teknik ini meningkatkan keterbacaan kode karena pengembang tidak perlu membuat nama metode yang berbeda-beda untuk operasi serupa yang hanya berbeda pada tipe atau jumlah masukannya.

## Attribute
Beberapa aturan dan variasi utama dalam modul Java Method Overloading meliputi:<br>
• Perbedaan Tipe Data Parameter: Dua metode bernama sama dapat dibedakan berdasarkan tipe argumennya, misalnya `int` dan `double`.<br>
• Perbedaan Jumlah Parameter: Metode dapat menerima jumlah parameter yang berbeda (misal 2 parameter vs 3 parameter).<br>
• Perbedaan Urutan Tipe Parameter: Metode tetap valid di-*overload* jika urutan tipe datanya dibalik, seperti `(String, int)` dan `(int, String)`.<br>
• Tipe Kembalian (Return Type): Perbedaan pada *return type* saja tanpa mengubah daftar parameter tidak dianggap sebagai *method overloading* yang sah dan akan menyebabkan galat kompilasi.<br>

## Example

### Code Snippet 1
```java
// Overloading berdasarkan perbedaan tipe data parameter (int vs double)
public class Main {
  static int tambah(int x, int y) {
    return x + y;
  }

  static double tambah(double x, double y) {
    return x + y;
  }

  public static void main(String[] args) {
    System.out.println("Int: " + tambah(8, 5));
    System.out.println("Double: " + tambah(4.3, 6.26));
  }
}
```

### Code Snippet 2
```java
// Overloading berdasarkan perbedaan jumlah parameter (2 vs 3 angka)
public class Main {
  static int hitung(int a, int b) {
    return a + b;
  }

  static int hitung(int a, int b, int c) {
    return a + b + c;
  }

  public static void main(String[] args) {
    System.out.println("2 parameter: " + hitung(10, 20));
    System.out.println("3 parameter: " + hitung(10, 20, 30));
  }
}
```

### Code Snippet 3
```java
// Overloading berdasarkan perbedaan urutan tipe parameter
public class Main {
  static void cetakInfo(String nama, int umur) {
    System.out.println("Nama: " + nama + ", Umur: " + umur);
  }

  static void cetakInfo(int umur, String nama) {
    System.out.println("Umur: " + umur + ", Nama: " + nama);
  }

  public static void main(String[] args) {
    cetakInfo("Budi", 20);
    cetakInfo(21, "Siti");
  }
}
```

### Code Snippet 4
```java
// Overloading untuk menghitung luas bangun datar (persegi vs persegi panjang)
public class Main {
  static int luas(int sisi) {
    return sisi * sisi;
  }

  static int luas(int panjang, int lebar) {
    return panjang * lebar;
  }

  public static void main(String[] args) {
    System.out.println("Luas persegi: " + luas(5));
    System.out.println("Luas persegi panjang: " + luas(6, 4));
  }
}
```

### Code Snippet 5
```java
// Overloading pada metode sapaan (tanpa parameter vs dengan parameter nama)
public class Main {
  static void sapa() {
    System.out.println("Halo, selamat datang!");
  }

  static void sapa(String nama) {
    System.out.println("Halo, " + nama + "!");
  }

  public static void main(String[] args) {
    sapa();
    sapa("Andi");
  }
}
```

## Security and Privacy

- **Ambiguitas pemanggilan method**: Penggunaan parameter bertipe mirip (misalnya `int` vs `long`, atau `Object` vs `String`) berpotensi memicu pemanggilan *overload* yang tidak diharapkan apabila terjadi *type promotion* otomatis, sehingga logika validasi bisa terlewat.
- **Validasi input konsisten**: Pastikan setiap variasi *method overload* menerapkan validasi dan sanitasi data yang sama agar tidak ada celah keamanan pada salah satu versi method.
- **Jangan sembunyikan logika sensitif**: Memisahkan perilaku berbeda hanya lewat perbedaan parameter dapat menyulitkan proses *code review* dan audit keamanan.

## Technical Summary
• Compile-Time Polymorphism: *Method overloading* merupakan bentuk polimorfisme statis (*compile-time polymorphism*), karena kompiler Java menentukan metode mana yang dipanggil berdasarkan tanda tangan parameter (*method signature*) saat kompilasi.<br>
• Promosi Tipe Otomatis: Jika tidak ditemukan kecocokan tipe data secara persis, Java dapat mempromosikan tipe argumen yang lebih kecil ke tipe yang lebih besar (misalnya `int` dipromosikan menjadi `double`).

## Spesifications
• The Java Language Specification (JLS §8.4.9 — Overloading) — Spesifikasi resmi Oracle mengenai aturan deklarasi dan resolusi metode yang di-*overload*.<br>
• Java Virtual Machine (JVM) Method Resolution — Mengatur pemanggilan metode spesifik pada tingkat *bytecode* melalui instruksi `invokestatic` atau `invokevirtual`.

## Compability

| Lingkungan / Versi | Dukungan | Keterangan |
| :--- | :---: | :--- |
| Java SE 1.0 – Java 21+ LTS | Didukung Penuh | Fitur inti bahasa Java sejak rilis awal dan didukung di semua versi JDK. |
| OpenJDK / Oracle JDK | Didukung Penuh | Kompatibel penuh di seluruh distribusi JDK. |
| Windows / macOS / Linux | Didukung Penuh | Berjalan lintas platform di atas Java Virtual Machine (JVM). |

## Reference
• Refsnes Data. (2026). Java Method Overloading. W3Schools. w3schools.com<br>
