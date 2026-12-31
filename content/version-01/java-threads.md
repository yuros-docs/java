---
date: 2026-12-24T09:00:00+07:00
title: "threads"
group: "java"
sorts: 
terms: "programing"
owner: Aston Kelana Untara
description: "dokumentasi threads java"
---

## General

- start():
  Memulai eksekusi sebuah thread baru. Method ini akan memanggil method run()
  di dalam alur eksekusi (thread) yang terpisah.

- run():
  Berisi blok kode yang akan dijalankan oleh thread. Method ini berasal dari
  class Thread maupun interface Runnable dan wajib di-override saat membuat
  thread.

- isAlive():
  Mengecek apakah suatu thread masih berjalan atau sudah selesai dieksekusi.
  Mengembalikan nilai boolean (true jika masih aktif, false jika sudah selesai).
  Biasanya digunakan dalam loop `while(thread.isAlive())` untuk mencegah
  masalah konkurensi (concurrency problems).

- main(String[] args):
  Titik awal (entry point) eksekusi program utama (main thread).

## Attribute

- public static int amount = 0;
  Atribut bertipe integer statis yang dibagikan (shared) antara main thread
  dan thread baru untuk mendemonstrasikan bagaimana nilai variabel menjadi
  tidak dapat diprediksi (unpredictable) saat diakses bersamaan (race condition).

## Example

[Snippet 1: Membuat RegExp dan hasMatch()]
```
void main() {
  RegExp digits = RegExp(r'\d');
  print(digits.hasMatch('Room 12'));   // Output: true
  print(digits.hasMatch('Kitchen'));   // Output: false
}
```
[Snippet 2: Pola Validasi PIN & Opsi caseSensitive]
```
void main() {
  RegExp pin = RegExp(r'^\d{4}$');
  print(pin.hasMatch('1234'));         // Output: true
  print(pin.hasMatch('12345'));        // Output: false
  print(pin.hasMatch('12a4'));         // Output: false

  RegExp cat = RegExp(r'cat', caseSensitive: false);
  print(cat.hasMatch('My CAT is black')); // Output: true
}
```
[Snippet 3: Mencari Kecocokan dengan firstMatch() dan allMatches()]
```
void main() {
  RegExp number = RegExp(r'\d+');
  RegExpMatch? match = number.firstMatch('Order 45 has 3 items');
  if (match != null) {
    print(match.group(0));             // Output: 45
    print(match.start);                // Output: 6
  }

  RegExp word = RegExp(r'\w+');
  String text = 'red, green, blue';
  List colors = word.allMatches(text).map((m) => m.group(0)!).toList();
  print(colors);                       // Output: [red, green, blue]
}
```
[Snippet 4: Mengambil Bagian Teks dengan Groups & Named Groups]
```
void main() {
  RegExp datePattern = RegExp(r'(\d{4})-(\d{2})-(\d{2})');
  RegExpMatch? dateMatch = datePattern.firstMatch('The party is on 2026-12-24.');
  if (dateMatch != null) {
    print('Year: ${dateMatch.group(1)}');  // Output: Year: 2026
    print('Month: ${dateMatch.group(2)}'); // Output: Month: 12
    print('Day: ${dateMatch.group(3)}');   // Output: Day: 24
  }

  RegExp email = RegExp(r'(?<user>\w+)@(?<domain>[\w.]+)');
  RegExpMatch? emailMatch = email.firstMatch('Write to anna@example.com today');
  if (emailMatch != null) {
    print(emailMatch.namedGroup('user'));   // Output: anna
    print(emailMatch.namedGroup('domain')); // Output: example.com
  }
}
```
[Snippet 5: Mengganti dan Memecah Teks (replaceAll, split, contains)]
```
void main() {
  String phone = 'Call 555-123-4567 now';
  String hidden = phone.replaceAll(RegExp(r'\d'), '*');
  print(hidden); // Output: Call ***-***-**** now

  String fruits = 'apple, banana;cherry kiwi';
  print(fruits.split(RegExp(r'[,;\s]+'))); // Output: [apple, banana, cherry, kiwi]
  print(fruits.contains(RegExp(r'\d')));   // Output: false
}
```

## Security and Privacy

- Akses & Isolasi Data: Materi Java Threads tidak membahas privasi pengguna
  (seperti GDPR/enkripsi), melainkan fokus pada isolasi data antar-thread.
- Pada contoh W3Schools, atribut `amount` menggunakan modifier `public static`,
  yang membuatnya dapat diakses dan dimodifikasi secara bebas oleh berbagai
  thread.
- Rekomendasi Keamanan/Privasi Data Internal (Thread Safety):
  Untuk menjaga integritas dan privasi state sebuah objek saat menggunakan
  multi-threading, sebaiknya:
  1. Hindari berbagi atribut antar-thread jika tidak diperlukan.
  2. Gunakan access modifier `private` untuk atribut internal bila memungkinkan.
  3. Gunakan mekanisme koordinasi seperti `isAlive()`, `synchronized`, atau
     variabel lokal agar satu thread tidak merusak data yang sedang digunakan
     thread lain.

## Technical Summary

- Definisi: Thread memungkinkan sebuah program Java berjalan lebih efisien
  dengan melakukan banyak hal secara bersamaan (concurrency/parallelism) di
  latar belakang tanpa mengganggu program utama.
- Dua Cara Pembuatan Thread:
  1. Extends `Thread`: Class mewarisi class `Thread` dan meng-override `run()`.
     Kekurangan: Tidak bisa mewarisi (extend) class lain karena Java hanya
     mendukung single inheritance.
  2. Implements `Runnable`: Class mengimplementasikan interface `Runnable`
     dan meng-override `run()`. Kelebihan: Class tetap bisa mewarisi class lain.
- Concurrency Problems: Karena thread berjalan secara paralel, urutan eksekusi
  kode tidak dapat dipastikan. Jika beberapa thread membaca dan menulis ke
  variabel yang sama secara bersamaan, nilai akhir menjadi tidak menentu.
- Solusi Dasar: Meminimalkan shared attributes dan memanfaatkan method
  `isAlive()` untuk memastikan thread selesai bekerja sebelum variabelnya
  digunakan kembali.

## Spesifications

Java threads are governed by the Java Language Specification (JLS Chapter 17), the Java Memory Model (JMM, revised in JSR 133), and the java.lang.Thread / java.util.concurrent APIs—defining how lightweight execution paths are created, scheduled, synchronized, and isolated across hardware architectures.

## Compability

| Komponen | Jenis | Ketersediaan Awal | Dukungan & Kompatibilitas |
| :--- | :--- | :--- | :--- |
| `java.lang.Thread` | Class | Java 1.0 (JDK 1.0) | Didukung di semua versi Java (Java 8, 11, 17, 21, hingga versi terbaru). |
| `java.lang.Runnable` | Interface | Java 1.0 (JDK 1.0) | Menjadi *Functional Interface* sejak Java 8 (mendukung ekspresi Lambda). |
| `start()`, `run()`, `isAlive()` | Method | Java 1.0 | Kompatibel secara penuh lintas sistem operasi (Windows, macOS, Linux) karena dikelola oleh Java Virtual Machine (JVM). |

## Reference

W3Schools. (n.d.). HTML cite attribute. https://www.w3schools.com/java/java_threads.asp
