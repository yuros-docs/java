---
Date: 2026-12-28
Title: "Java For Loop"
Group: "Java"
Sorts: 17
Terms: "Programing"
Owner: Mohandes Faiz Ezzati
Description: "Dokumentasi penggunaan struktur perulangan Java For Loop meliputi For Loop dasar, Nested Loops, For-Each Loop, dan contoh penerapannya."
---

## General
Perulangan `for` dalam bahasa pemrograman Java digunakan ketika jumlah iterasi atau perulangan blok kode sudah diketahui secara pasti [1.3.1]. Selain perulangan `for` standar, Java juga mendukung perulangan bersarang (*Nested Loops*) untuk memproses struktur multidimensi serta perulangan `for-each` untuk menelusuri elemen di dalam array atau koleksi secara ringkas [1.3.2, 1.4.1].

## Attribute
Beberapa komponen dan variasi utama dalam modul Java For Loop meliputi:<br>
• Statement 1 (Inisialisasi): Dijalankan satu kali sebelum eksekusi blok kode dimulai untuk mendeklarasikan variabel penghitung [1.3.1].<br>
• Statement 2 (Kondisi): Menentukan syarat berjalannya blok kode; perulangan berhenti saat kondisi bernilai `false` [1.3.1].<br>
• Statement 3 (Increment/Decrement): Dijalankan setiap kali blok kode selesai dieksekusi untuk memperbarui nilai penghitung [1.3.1].<br>
• Nested Loops: Perulangan di dalam perulangan (*outer loop* dan *inner loop*), di mana *inner loop* dieksekusi penuh pada setiap satu iterasi *outer loop* [1.4.1].<br>
• For-Each Loop (`for (type variable : arrayname)`): Sintaksis khusus untuk membaca seluruh elemen array secara berurutan tanpa menggunakan indeks [1.3.2].<br>

## Example

Contain of example of code

### Contoh 1
![Java-For-Loop 1](https://github.com/fais-lib/remed-algo/blob/main/java/images/java-for-loop1.png)

### Contoh 2
![Java-For-Loop 2](https://github.com/fais-lib/remed-algo/blob/main/java/images/java-for-loop2.png)

### Contoh 3
![Java-For-Loop 3](https://github.com/fais-lib/remed-algo/blob/main/java/images/java-for-loop3.png)

### Contoh 4
![Java-For-Loop 4](https://github.com/fais-lib/remed-algo/blob/main/java/images/java-for-loop4.png)

### Contoh 5
![Java-For-Loop 5](https://github.com/fais-lib/remed-algo/blob/main/java/images/java-for-loop5.png)

## Technical Summary
• Efisiensi Iterasi Terukur: Penggunaan `for` loop standar memberikan kendali penuh terhadap indeks awal, langkah kenaikan, dan batas akhir iterasi dibandingkan `while` loop [1.3.1, 1.3.2].<br>
• Keterbatasan For-Each Loop: Perulangan `for-each` hanya membaca nilai elemen secara berurutan (*read-only* terhadap struktur indeks) sehingga tidak cocok digunakan jika program perlu mengubah isi array berdasarkan nomor indeksnya [1.3.2].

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
• Refsnes Data. (2026). Java For Loop. W3Schools. w3schools.com [1.3.1]<br>