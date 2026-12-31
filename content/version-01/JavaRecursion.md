---
date: 2026-12-28
title: "Java Recursion"
group: "Java"
sorts: 24
terms: "Programing"
owner: Alif Aswangga Sasikirana Firas
description: "Dokumentasi teknik pemrograman rekursi (Recursion) di Java beserta kondisi berhenti (Halting Condition)."
---

## General
Rekursi (*Recursion*) dalam bahasa pemrograman Java adalah teknik ketika sebuah metode memanggil dirinya sendiri untuk memecah permasalahan yang kompleks menjadi bagian-bagian masalah yang lebih kecil dan sederhana. Agar fungsi rekursif tidak berjalan tanpa henti, setiap metode rekursif wajib memiliki kondisi berhenti (*halting condition* atau *base case*).

## Attribute
Beberapa konsep dan komponen utama dalam modul Java Recursion meliputi:<br>
• Recursive Call: Pemanggilan kembali metode yang sama di dalam tubuh metode itu sendiri dengan argumen yang berubah.<br>
• Halting Condition (Base Case): Kondisi logika yang menghentikan pemanggilan diri sendiri agar tidak terjadi rekursi tak terbatas (*infinite recursion*).<br>
• Call Stack: Struktur tumpukan memori yang menyimpan status dan nilai parameter setiap kali pemanggilan rekursif terjadi hingga mencapai kondisi berhenti.<br>

## Example

### Code Snippet 1
```java
// Menjumlahkan deret angka dari 1 sampai k (1 + 2 + ... + 10)
public class Main {
  public static int sum(int k) {
    if (k > 0) {
      return k + sum(k - 1);
    } else {
      return 0;
    }
  }

  public static void main(String[] args) {
    int hasil = sum(10);
    System.out.println("Total 1 sampai 10: " + hasil);
  }
}
```

### Code Snippet 2
```java
// Menjumlahkan rentang angka tertentu (dari start sampai end)
public class Main {
  public static int sumRange(int start, int end) {
    if (end > start) {
      return end + sumRange(start, end - 1);
    } else {
      return end;
    }
  }

  public static void main(String[] args) {
    int hasil = sumRange(5, 10);
    System.out.println("Total 5 sampai 10: " + hasil);
  }
}
```

### Code Snippet 3
```java
// Hitung mundur (Countdown) menggunakan rekursi
public class Main {
  public static void hitungMundur(int n) {
    if (n > 0) {
      System.out.print(n + " ");
      hitungMundur(n - 1);
    }
  }

  public static void main(String[] args) {
    hitungMundur(5); // Output: 5 4 3 2 1
  }
}
```

### Code Snippet 4
```java
// Menghitung nilai Faktorial (n!) menggunakan rekursi
public class Main {
  public static int faktorial(int n) {
    if (n > 1) {
      return n * faktorial(n - 1);
    } else {
      return 1;
    }
  }

  public static void main(String[] args) {
    System.out.println("5! = " + faktorial(5)); // Output: 120
  }
}
```

### Code Snippet 5
```java
// Menghitung deret Fibonacci ke-n menggunakan rekursi
public class Main {
  public static int fibonacci(int n) {
    if (n <= 1) {
      return n;
    }
    return fibonacci(n - 1) + fibonacci(n - 2);
  }

  public static void main(String[] args) {
    System.out.println("Fibonacci ke-6: " + fibonacci(6)); // Output: 8
  }
}
```

## Security and Privacy

- **Risiko *StackOverflowError* (DoS)**: Rekursi tanpa *base case* yang kuat atau dengan input kedalaman berlebihan dari pengguna dapat memenuhi *call stack* dan menyebabkan aplikasi *crash* (*Denial of Service*).
- **Validasi batas kedalaman**: Selalu batasi jumlah maksimum pemanggilan rekursif (atau pertimbangkan solusi iteratif) jika kedalaman rekursi dipengaruhi oleh input eksternal.
- **Konsumsi memori sensitif**: Setiap pemanggilan rekursif menyimpan salinan parameter dan variabel lokal di *stack frame*; hindari meneruskan data sensitif berukuran besar berulang kali ke dalam fungsi rekursif.

## Technical Summary
• Risiko StackOverflowError: Setiap pemanggilan rekursif mengalokasikan bingkai (*frame*) baru pada memori *JVM Call Stack*; jika kondisi berhenti tidak pernah tercapai atau kedalaman rekursi terlalu besar, program akan berhenti dengan galat `StackOverflowError`.<br>
• Rekursi vs Iterasi: Rekursi membuat algoritma hierarkis (seperti penelusuran struktur pohon atau faktorial) lebih ringkas ditulis, meskipun perulangan biasa (*loop*) umumnya lebih hemat memori.

## Spesifications
• The Java Language Specification (JLS §15.12 — Method Invocation Expressions) — Mengatur mekanisme evaluasi argumen dan pemanggilan metode berulang di dalam Java.<br>
• Java Virtual Machine (JVM Specification §2.5.2 — Java Virtual Machine Stacks) — Mendefinisikan pengelolaan *stack frames* untuk setiap pemanggilan metode rekursif.

## Compability

| Lingkungan / Versi | Dukungan | Keterangan |
| :--- | :---: | :--- |
| Java SE 1.0 – Java 21+ LTS | Didukung Penuh | Mendukung pemanggilan metode rekursif pada metode `static` maupun *instance*. |
| OpenJDK / Oracle JDK | Didukung Penuh | Ukuran *call stack* dapat disesuaikan melalui opsi JVM `-Xss`. |
| Windows / macOS / Linux | Didukung Penuh | Berjalan lintas platform di atas Java Virtual Machine (JVM). |

## Reference
• Refsnes Data. (2026). Java Recursion. W3Schools. w3schools.com<br>
