---
date: 2026-12-25T21:09:00+0700
title: Java Break/Continue Statement
group: Java
sorts: 18
terms: programing
owner: Aliffia Fitri Syaqillah
description: Penggunaan pernyataan break dan continue pada perulangan Java
---

## General

Break: Pernyataan break digunakan untuk menghentikan perulangan (loop) secara langsung ketika kondisi tertentu terpenuhi. Dengan begitu, program tidak perlu menjalankan seluruh proses perulangan sampai batas akhirnya.

Continue: Pernyataan continue digunakan untuk melewati satu putaran perulangan ketika kondisi tertentu terpenuhi, kemudian melanjutkan perulangan ke putaran berikutnya.

## Attribute

| Informasi | Penjelasan |
| --- | --- |
| Combining Break and Continue | Pernyataan break dan continue juga dapat digunakan secara bersamaan dalam satu perulangan. continue digunakan untuk melewati nilai tertentu, sedangkan break digunakan untuk menghentikan perulangan sepenuhnya. |
| Break and Continue in While Loop | Pernyataan break dan continue juga dapat digunakan dalam perulangan while. Keduanya memiliki fungsi yang sama seperti pada perulangan for, yaitu menghentikan perulangan atau melewati satu putaran tertentu. |
| Real-Life Example | Pernyataan break dan continue dapat digunakan dalam pengolahan kumpulan angka. Misalnya, program ingin melewati angka negatif, tetapi menghentikan perulangan ketika menemukan angka 0. |

## Example

### code snipet 1: Break (for)

```java
for (int i = 1; i < 8; i++) {
  if (i == 5) {
    break;
  }
  System.out.println(i);
}
```

Output:

```
1
2
3
4
```

Pada kode tersebut, perulangan dimulai dari angka 1 dan akan terus bertambah selama nilai i kurang dari 8. Ketika nilai i mencapai 5, perintah break akan menghentikan perulangan. Oleh karena itu, angka 5 sampai 7 tidak ditampilkan.

### code snipet 2: Continue (for)

```java
for (int i = 1; i < 8; i++) {
  if (i == 5) {
    continue;
  }
  System.out.println(i);
}
```

Output:

```
1
2
3
4
6
7
```

Pada kode tersebut, perulangan dimulai dari angka 1 sampai 7. Ketika nilai i mencapai 5, perintah continue akan melewati proses menampilkan angka tersebut. Setelah itu, perulangan tetap dilanjutkan sehingga angka 6 dan 7 masih ditampilkan.

### code snipet 3: Kombinasi Break dan Continue (for)

```java
for (int i = 1; i < 7; i++) {
  if (i == 3) {
    continue;
  }
  if (i == 5) {
    break;
  }
  System.out.println(i);
}
```

Output:

```
1
2
4
```

Pada kode tersebut, perulangan dimulai dari angka 1 sampai 6. Ketika nilai i mencapai 3, perintah continue membuat angka tersebut dilewati. Selanjutnya, ketika nilai i mencapai 5, perintah break menghentikan seluruh perulangan. Jadi, angka yang ditampilkan hanya 1, 2, dan 4.

### code snipet 4: Break dan Continue (while)

**Break**

```java
int i = 1;
while (i < 8) {
  System.out.println(i);
  i++;
  if (i == 5) {
    break;
  }
}
```

Output:

```
1
2
3
4
```

Pada kode tersebut, perulangan while dimulai dari angka 1. Nilai i akan ditampilkan dan bertambah satu setiap putaran. Ketika nilai i menjadi 5, perintah break menghentikan perulangan sehingga angka 5 dan seterusnya tidak ditampilkan.

**Continue**

```java
int i = 1;
while (i < 8) {
  if (i == 5) {
    i++;
    continue;
  }
  System.out.println(i);
  i++;
}
```

Output:

```
1
2
3
4
6
7
```

Pada kode tersebut, perulangan akan menampilkan angka dari 1 sampai 7, tetapi angka 5 dilewati menggunakan continue. Perintah i++ sebelum continue berfungsi menambah nilai i agar perulangan tetap berjalan dan tidak terus berada pada angka yang sama.

### code snipet 5: Real-Life Example (for-each)

```java
int[] numbers = {6, -2, 8, 0, 10};

for (int n : numbers) {
  if (n < 0) {
    continue;
  }
  if (n == 0) {
    break;
  }
  System.out.println(n);
}
```

Output:

```
6
8
```

Pada kode tersebut, variabel numbers berisi kumpulan angka yang akan diperiksa satu per satu menggunakan perulangan for-each. Jika ditemukan angka negatif, continue akan melewati angka tersebut. Sementara itu, jika ditemukan angka 0, break akan menghentikan perulangan. Oleh karena itu, hanya angka 6 dan 8 yang ditampilkan.

## Security and Privacy
Materi ini tidak memproses data pribadi. Namun, penempatan `break` dan `continue` perlu diperhatikan. Pada perulangan `while`, jika nilai `i` tidak ditambah sebelum `continue`, perulangan dapat berjalan tanpa henti dan membuat program tidak merespons.

## Technical Summary
Pernyataan `break` menghentikan perulangan, sedangkan `continue` melewati satu putaran lalu melanjutkan ke putaran berikutnya. Keduanya dapat digunakan pada perulangan `for`, `for-each`, dan `while`.

## Spesifications
Pernyataan `break` dan `continue` ditulis di dalam perulangan, pada materi ini di dalam kondisi `if`.

 ## Compatibility
| Platform | Mendukung `break` dan `continue` | Keterangan |
|---|---|---|
| Desktop | Ya | Aplikasi desktop berbasis Java |
| Server | Ya | Aplikasi server berbasis Java |
| Android | Ya | Aplikasi Android yang menggunakan Java |

## Reference
W3Schools. (n.d.). *Java break and continue*. Retrieved December 25, 2026, from https://www.w3schools.com/java/java_break.asp
