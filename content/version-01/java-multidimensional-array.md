---
date: 2026-12-28T20:38:00+07:00
title: "Java Multi-Dimensional Arrays"
group: "Java"
sorts: 19
terms: "programing"
owner: Alisa Andini Berliana Fitri
description: "Working with arrays of arrays in Java, including access, modification and loops"
---

## General
Multidimensional Array adalah array yang berisi array lain. Digunakan untuk menyimpan data dalam bentuk tabel yang memiliki baris (*rows*) dan kolom (*columns*).

**1. Membuat Array Dua Dimensi (2D Array)**

Gunakan dua pasang tanda kurung siku `[][]`. Setiap baris ditulis dalam kurung kurawal `{}`.

```java
int[][] myNumbers = {
    {1, 4, 2},
    {3, 6, 8}
};
```

| Indeks Baris | Kolom 0 | Kolom 1 | Kolom 2 |
| ------------ | ------- | ------- | ------- |
| Baris 0      | 1       | 4       | 2       |
| Baris 1      | 3       | 6       | 8       |

- Baris pertama: `{1, 4, 2}`
- Baris kedua: `{3, 6, 8}`

**2. Mengakses Elemen (Access Elements)**

Gunakan dua indeks: indeks pertama untuk baris dan indeks kedua untuk kolom.

**Sintaks:**

```java
namaArray[indeksBaris][indeksKolom]
```

Contoh 1:

```java
int[][] myNumbers = {
    {1, 4, 2},
    {3, 6, 8}
};

System.out.println(myNumbers[1][2]);
```

Output:

```plaintext
8
```

Contoh 2:

```java
System.out.println(myNumbers[0][1]);
```

Output:

```plaintext
4
```

**Catatan:** Indeks array dimulai dari `0`.

**3. Mengubah Nilai Elemen (Change Element Values)**

Gunakan indeks baris dan kolom untuk mengubah nilai elemen.

Contoh:

```java
int[][] myNumbers = {
    {1, 4, 2},
    {3, 6, 8}
};

myNumbers[1][2] = 9;

System.out.println(myNumbers[1][2]);
```

Output:

```plaintext
9
```

**4. Mengetahui Jumlah Baris dan Kolom (Rows and Columns)**

- `namaArray.length`: Menghitung jumlah baris.
- `namaArray[indeksBaris].length`: Menghitung jumlah elemen pada baris tertentu.

Contoh:

```java
int[][] myNumbers = {
    {1, 4, 2},
    {3, 6, 8, 5, 2}
};

System.out.println("Rows: " + myNumbers.length);
System.out.println("Cols in row 0: " + myNumbers[0].length);
System.out.println("Cols in row 1: " + myNumbers[1].length);
```

Output:

```plaintext
Rows: 2
Cols in row 0: 3
Cols in row 1: 5
```

**Catatan:** Setiap baris dalam array dua dimensi boleh memiliki jumlah elemen yang berbeda.

**5. Melakukan Perulangan pada Array Multidimensi (Loop Through a Multidimensional Array)**

**a. Menggunakan Nested `for` Loop**

Perulangan `for` di dalam `for` untuk mengakses setiap elemen berdasarkan indeks baris dan kolom.

```java
for (int row = 0; row < myNumbers.length; row++) {
    for (int col = 0; col < myNumbers[row].length; col++) {
        System.out.println(
            "myNumbers[" + row + "][" + col + "] = "
            + myNumbers[row][col]
        );
    }
}
```

**b. Menggunakan Nested `for-each` Loop**

Perulangan `for-each` di dalam `for-each` untuk mengakses seluruh elemen tanpa menggunakan indeks secara langsung.

```java
int[][] myNumbers = {
    {1, 4, 2},
    {3, 6, 8, 5, 2}
};

for (int[] row : myNumbers) {
    for (int num : row) {
        System.out.println(num);
    }
}
```

Output:

```plaintext
1
4
2
3
6
8
5
2
```

## Attribute
---

## Example

### code snipet 1

**Mengakses elemen.** Indeks pertama adalah baris, indeks kedua adalah kolom.

```java
int[][] myNumbers = { {5, 7, 9}, {2, 4, 6} };
System.out.println(myNumbers[1][2]); // 6
```

### code snipet 2

**Mengubah nilai elemen.**

```java
int[][] myNumbers = { {5, 7, 9}, {2, 4, 6} };
myNumbers[0][1] = 10;
System.out.println(myNumbers[0][1]); // 10
```

### code snipet 3

**Jumlah baris dan kolom.** Panjang tiap baris boleh berbeda.

```java
int[][] myNumbers = { {1, 2}, {3, 4, 5} };
System.out.println(myNumbers.length); // 2
System.out.println(myNumbers[0].length); // 2
System.out.println(myNumbers[1].length); // 3
```

### code snipet 4

**Perulangan for di dalam for.**

```java
int[][] myNumbers = { {1, 2}, {3, 4} };
for (int row = 0; row < myNumbers.length; row++) {
  for (int col = 0; col < myNumbers[row].length; col++) {
    System.out.println("myNumbers[" + row + "][" + col + "] = " + myNumbers[row][col]);
  }
}
// myNumbers[0][0] = 1
// myNumbers[0][1] = 2
// myNumbers[1][0] = 3
// myNumbers[1][1] = 4
```

### code snipet 5

**Perulangan for-each.**

```java
int[][] myNumbers = { {10, 20}, {30, 40, 50} };
for (int[] row : myNumbers) {
  for (int num : row) {
    System.out.println(num);
  }
}
// 10, 20, 30, 40, 50 (masing-masing satu baris)
```

## Security and Privacy

---

## Technical Summary

---

## Spesifications

---

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference

W3Schools. (t.t.). Java multidimensional arrays. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/java/java_arrays_multi.asp
