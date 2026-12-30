---
date: 2026-12-27T22:30:00+07:00
title: "JAVA WHILE LOOP"
group: "JAVA"
sorts: 16
terms: "programing, JAVA, JAVA WHILE LOOP"
owner: Habil Aditya Darmawan
description: "penjelasan dokumentasi mengemai java while loop"
---

## General

### JAVA WHILE LOOP
Perulangan (loop) dapat mengeksekusi blok kode selama kondisi tertentu bernilai benar (true). Perulangan sangat berguna karena dapat menghemat waktu, mengurangi kesalahan, serta membuat kode lebih mudah dibaca. Perulangan `while` akan mengulang blok kode selama kondisi yang ditentukan bernilai benar. Jika kondisinya salah sejak awal, blok kode tidak akan dijalankan sama sekali.
 
Bentuk umum syntax dari `while`:
```
while (condition) {
  // code block to be executed
}
```
Variabel `i` merupakan variabel penghitung yang paling umum digunakan dalam perulangan sederhana karena bentuknya singkat dan lazim digunakan, serta merupakan singkatan dari index atau iterator. Nilai variabel yang digunakan dalam kondisi harus diubah, misalnya dengan `i++`, karena jika tidak perulangan tidak akan pernah berakhir.

### THE DO/WHILE LOOP
Perulangan `do/while` merupakan varian dari perulangan `while`. Perulangan ini mengeksekusi blok kode satu kali sebelum memeriksa kondisinya, lalu terus mengulang selama kondisi tetap bernilai benar. Perilaku ini berguna ketika suatu tindakan harus dilakukan setidaknya satu kali, misalnya menampilkan pesan atau meminta masukan dari pengguna.

Bentuk umum syntax dari `do/while`:
```
do {
  // code block to be executed
}
while (condition);
```

## Attribute
JAVA WHILE LOOP berfungsi untuk mengulang blok kode dengan memeriksa kondisi sebelum blok dijalankan, sedangkan JAVA DO/WHILE LOOP memeriksa kondisi setelah blok dijalankan. Kata kunci yang digunakan adalah `while` dan `do`.

## Example

### code snippet 1
 
Kode di dalam perulangan `while` terus dijalankan selama variabel `i` bernilai kurang dari 5:
 
```java
int i = 0;
while (i < 5) {
  System.out.println(i);
  i++;
}
```
 
Hasil:
 
```
0
1
2
3
4
```
 
### code snippet 2
 
Perulangan `while` juga dapat digunakan untuk hitung mundur. Contoh berikut menghitung dari 3 hingga 1, lalu mencetak "Happy New Year!!" di bagian akhir:
 
```java
int countdown = 3;
 
while (countdown > 0) {
  System.out.println(countdown);
  countdown--;
}
 
System.out.println("Happy New Year!!");
```
 
Hasil:
 
```
3
2
1
Happy New Year!!
```
 
### code snippet 3
 
Jika kondisi bernilai *false* sejak awal, kode di dalam perulangan `while` tidak akan pernah dijalankan:
 
```java
int i = 10;
 
while (i < 5) {
  System.out.println("This will never be printed");
  i++;
}
```
 
Hasil:
 
Tidak ada keluaran.
 
### code snippet 4
 
Perulangan `do/while` mengeksekusi blok kode terlebih dahulu, kemudian memeriksa kondisinya:
 
```java
int i = 0;
do {
  System.out.println(i);
  i++;
}
while (i < 5);
```
 
Hasil:
 
```
0
1
2
3
4
```
 
### code snippet 5
 
Variabel `i` dimulai dari 10, sehingga kondisi `i < 5` bernilai *false*. Meskipun demikian, blok `do` tetap dijalankan satu kali:
 
```java
int i = 10;
 
do {
  System.out.println("i is " + i);
  i++;
} while (i < 5);
```
 
Hasil:
 
```
i is 10
```
 
### code snippet 6
 
Perulangan `while` yang dikombinasikan dengan `if...else` pada permainan Yatzy. Nilai 1 sampai 5 mencetak "No Yatzy.", sedangkan nilai 6 mencetak "Yatzy!":
 
```java
int dice = 1;
 
while (dice <= 6) {
  if (dice < 6) {
    System.out.println("No Yatzy.");
  } else {
    System.out.println("Yatzy!");
  }
  dice = dice + 1;
}
```
 
Hasil:
 
```
No Yatzy.
No Yatzy.
No Yatzy.
No Yatzy.
No Yatzy.
Yatzy!
```

## Security and Privacy

Dokumentasi sumber tidak menjelaskan dampak khusus penggunaan perulangan `while` dan `do/while` terhadap keamanan maupun privasi data. Oleh karena itu, tidak ada ketentuan keamanan atau privasi khusus yang dapat dicantumkan berdasarkan sumber tersebut.

## Technical Summary
Perulangan `while` memeriksa kondisi terlebih dahulu sehingga blok kode dapat tidak dijalankan sama sekali. Perulangan `do/while` menjalankan blok kode terlebih dahulu sehingga selalu dieksekusi setidaknya satu kali. Pada keduanya, kondisi harus pada akhirnya bernilai *false* agar perulangan berhenti.

## Spesifications
Tidak ada spesifikasi khusus yang diberikan oleh sumber dokumentasi

## Compability

| Teknologi | Kompatibilitas | Keterangan |
|----|----|----|
| Java (JDK 1.0 ke atas) | Didukung | `while` dan `do/while` merupakan pernyataan dasar bahasa Java. |
| Tipe kondisi | Terbatas | Kondisi harus bertipe `boolean` atau `Boolean`. |
| Kotlin | Didukung | Memiliki `while` dan `do/while` dengan konsep yang sama. |
| JavaScript | Didukung | Memiliki `while` dan `do/while` dengan bentuk penulisan yang mirip. |

## Reference
- W3Schools. (n.d.). Java while loop.
  https://www.w3schools.com/java/java_while_loop.asp
- W3Schools. (n.d.). Java do/while loop.
  https://www.w3schools.com/java/java_while_loop_do.asp
- W3Schools. (n.d.). Java while loop examples.
  https://www.w3schools.com/java/java_while_loop_reallife.asp


