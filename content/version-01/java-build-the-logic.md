---
date: 2026-12-24 09:00:00+07:00
title: "Java Build The Logic"
group: "Java"
sorts: 26 
terms: "programming"
owner: Susilawati
description: "Pembahasan mengenai Java."
---
# General
## 1. Pengertian Logic
`Logic` adalah langkah-langkah dan keputusan yang digunakan dalam program untuk mengubah input menjadi output. Dalam Java, banyak masalah dapat diselesaikan menggunakan beberapa pola dasar yang disebut `building blocks`.

## 2. Building Blocks
`Building Blocks` adalah bagian kode sederhana yang dapat digunakan untuk menyelesaikan berbagai masalah.
Terdapat empat pola dasar:
1. `Count`: Menghitung jumlah data.
2. `Sum`: Menjumlahkan nilai.
3. `Max or Min`: Mencari nilai terbesar atau terkecil.
4. `Search`: Mencari nilai tertentu.
**Contoh:**
```java
public class Main {
  public static void main(String[] args) {
    int[] points = {72, 95, 61, 88, 79};
    int count = 0;
    int sum = 0;
    int max = points[0];
    boolean found = false;
    for (int p : points) {
      if (p > 80) {
        count++;
      }
      sum += p;
      if (p > max) {
        max = p;
      }
      if (p == 100) {
        found = true;
      }
    }
    System.out.println("More than 80 points: " + count);
    System.out.println("Total points: " + sum);
    System.out.println("Best score: " + max);
    System.out.println("Anyone with 100? " + found);
  }
}
```
**Hasil:**
```text
More than 80 points: 2
Total points: 395
Best score: 95
Anyone with 100? false
```
## 3. Memilih Building Block
Pemilihan `building block` disesuaikan dengan pertanyaan yang ingin diselesaikan.
| Pertanyaan | Building Block |
|---|---|
| Berapa jumlah data? | Count |
| Berapa total nilai? | Sum |
| Berapa nilai tertinggi atau terendah? | Max or Min |
| Apakah ada nilai tertentu? | Search |
## 4. Tips Menyusun Logika
Beberapa hal yang perlu diperhatikan:
1. Perhatikan kata kunci dalam pertanyaan.
2. Tentukan nilai awal variabel.
3. Pilih pola yang sesuai.
4. Gunakan beberapa pola jika diperlukan.
Contohnya, untuk menghitung rata-rata, kita perlu menjumlahkan semua nilai lalu membaginya dengan jumlah data.

# Attributes
- `for`: mengulangi pemeriksaan data.
- `if`: memeriksa kondisi.
- `int`: menyimpan hitungan.
- `boolean`: menyimpan hasil pencarian `true/false`.

# Example
### Code Snippet 1: Count

```java
class Main { public static void main(String[] a) { int[] x={1,2,3}; int n=0; for(int v:x)n++; System.out.println(n); } }
```
**Penjelasan:** Menghasilkan 3.

### Code Snippet 2: Sum
```java
class Main { public static void main(String[] a) { int[] x={2,3,5}; int s=0; for(int v:x)s+=v; System.out.println(s); } }
```
**Penjelasan:** Menghasilkan 10.

### Code Snippet 3: Max
```java
class Main { public static void main(String[] a) { int[] x={5,10,7}; int m=x[0]; for(int v:x)if(v>m)m=v; System.out.println(m); } }
```
**Penjelasan:** Menghasilkan 10.

### Code Snippet 4: Min
```java
class Main { public static void main(String[] a) { int[] x={5,10,7}; int m=x[0]; for(int v:x)if(v<m)m=v; System.out.println(m); } }
```
**Penjelasan:** Menghasilkan 5.

### Code Snippet 5: Search
```java
class Main { public static void main(String[] a) { int[] ids={101,102,103}; boolean ada=false; for(int id:ids)if(id==102)ada=true; System.out.println(ada); } }
```
**Penjelasan:** Menghasilkan true.

# Security and Privacy
Logika yang salah bisa menghasilkan data stok atau pencarian yang keliru; perlu pengujian.

# Technical Summary
Pilih Count, Sum, Max/Min, atau Search sesuai jenis pertanyaan.

# Compatibility
| Teknologi | Keterangan |
|---|---|
| Java Arrays | Menyimpan kumpulan nilai. |
| Java Loops | Memeriksa nilai satu per satu. |
| Java Conditions | Menentukan tindakan berdasarkan kondisi. |

# Reference
W3Schools. (n.d.). *Java Build the Logic*. https://www.w3schools.com/java/java_problem_solving_logic.asp
