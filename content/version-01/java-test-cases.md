---
date: 2026-12-24 09:00:00+07:00
title: "Java Test Cases"
group: "Java"
sorts: 26 
terms: "programming"
owner: Susilawati
description: "Pembahasan mengenai Java Test Cases."
---
# General
## 1. Pengertian Test Case
`Test Case` adalah pengujian yang digunakan untuk memeriksa apakah program menghasilkan output yang benar.
Setiap `test case` memiliki dua bagian:
1. `Input`: Data yang dimasukkan.
2. `Expected Output`: Hasil yang diharapkan.
Contohnya adalah menentukan bilangan genap atau ganjil.
| Input | Expected Output |
|---|---|
| 7 | Odd |
| 4 | Even |
| 0 | Even |
| 13 | Odd |

## 2. Memeriksa Bilangan Genap atau Ganjil
Untuk menentukan bilangan genap atau ganjil, digunakan operator modulus (`%`).
Operator ini menghasilkan sisa pembagian.
Jika `n % 2 == 0`, maka bilangan tersebut genap. Jika tidak, bilangan tersebut ganjil.
**Contoh:**
```java
public class Main {
  public static void main(String[] args) {
    int n = 7;
    if (n % 2 == 0) {
      System.out.println("Even");
    } else {
      System.out.println("Odd");
    }
  }
}
```
**Hasil:**
```text
Odd
```
## 3. Output Harus Sesuai
Saat program diuji, output harus sama persis dengan hasil yang diharapkan.
Contohnya:
| Output | Hasil |
|---|---|
| Odd | Benar |
| odd | Salah |
| Odd! | Salah |
| The number is Odd | Salah |
Perbedaan huruf besar, tanda baca, atau tambahan kata dapat menyebabkan pengujian gagal.

## 4. Edge Cases
`Edge Cases` adalah pengujian menggunakan nilai yang tidak biasa untuk menemukan kemungkinan kesalahan dalam program.
Contohnya:
- Angka 0.
- Angka negatif.
- Angka yang sangat besar.
- Array kosong.
- Teks kosong.
Pada bilangan ganjil atau genap, angka 0 termasuk genap.
Sementara itu, angka -7 termasuk ganjil meskipun hasil `-7 % 2` dalam Java adalah -1.

## 5. Menjalankan Test Cases
Program dapat diuji menggunakan beberapa input untuk memastikan hasilnya benar.
Contoh pengujian:
| Input | Expected Output |
|---|---|
| 7 | Odd |
| 4 | Even |
| 0 | Even |
| 13 | Odd |
| -7 | Odd |
Pengujian membantu mengetahui apakah program sudah bekerja sesuai dengan yang diharapkan.

## 6. Menguji Kode Sendiri
Kita juga dapat membuat method untuk menguji kode secara otomatis.
**Contoh:**
```java
public class Main {
  static String evenOrOdd(int n) {
    if (n % 2 == 0) {
      return "Even";
    } else {
      return "Odd";
    }
  }
  static void test(int input, String expected) {
    String output = evenOrOdd(input);
    if (output.equals(expected)) {
      System.out.println("PASS: " + input);
    } else {
      System.out.println("FAIL: " + input);
    }
  }
  public static void main(String[] args) {
    test(7, "Odd");
    test(4, "Even");
    test(0, "Even");
    test(-7, "Odd");
  }
}
```
**Hasil:**
```text
PASS: 7
PASS: 4
PASS: 0
PASS: -7
```
Method `test()` membandingkan hasil program dengan hasil yang diharapkan.
Jika hasilnya sama, program menampilkan `PASS`. Jika berbeda, program menampilkan `FAIL`.

## 2. Attributes
- Input: nilai yang diuji.
- Expected output: hasil yang seharusnya.
- `PASS`/`FAIL`: hasil pemeriksaan.
- `edge case`: nilai khusus atau batas.
- `.equals()`: membandingkan teks di Java.

# Example
### Code Snippet 1: Jumlah buku
```java
class Main { public static void main(String[] a) { int hasil=5; System.out.println(hasil==5 ? "PASS" : "FAIL"); } }
```
**Penjelasan:** Memeriksa hasil yang diharapkan 5.

### Code Snippet 2: Stok nol
```java
class Main { public static void main(String[] a) { int stok=0; System.out.println(stok==0 ? "PASS" : "FAIL"); } }
```
**Penjelasan:** Menguji nilai batas 0.

### Code Snippet 3: ID buku
```java
class Main { public static void main(String[] a) { int id=101; System.out.println(id==101 ? "PASS" : "FAIL"); } }
```
**Penjelasan:** Memeriksa ID.

### Code Snippet 4: Batas pinjam
```java
class Main { public static void main(String[] a) { int pinjam=5; System.out.println(pinjam<=5 ? "PASS" : "FAIL"); } }
```
**Penjelasan:** Memeriksa batas peminjaman.

### Code Snippet 5: Sisa buku
```java
class Main { public static void main(String[] a) { int sisa=10-4; System.out.println(sisa==6 ? "PASS" : "FAIL"); } }
```
**Penjelasan:** Memeriksa perhitungan sisa buku.

# Security and Privacy
Pengujian membantu mengurangi kesalahan aplikasi, tetapi tidak menggantikan pengujian keamanan dan privasi.

# Technical Summary
Test case terdiri atas input, expected output, dan perbandingan hasil aktual.

# Compatibility
| Teknologi | Keterangan |
|---|---|
| JUnit | Framework pengujian otomatis Java. |
| Java String | Gunakan `.equals()` untuk membandingkan teks. |
| CI/CD | Tes dapat dijalankan otomatis sebelum deployment. |

# Reference
W3Schools. (n.d.). *Java Test Cases*. https://www.w3schools.com/java/java_problem_solving_tests.asp

