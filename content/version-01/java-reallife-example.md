---
date: 2026-12-26 13:50:00 +0700
title: java-reallife-examples
group: java
sorts: 14
terms: programming
owner: Anggita Nur Azzahra
description: Contoh pemakaian if...else sehari-hari
---
 
## General
 
Di bagian ini aku kumpulkan contoh `if...else` yang dekat dengan keseharian.
 
Contohnya dipakai buat cek kode pintu, menentukan angka positif atau negatif, cek umur pemilih, angka genap atau ganjil, suhu, dan hak akses sistem.
 
Di sini `if`, `else if`, dan `else` dipakai untuk masalah sehari-hari. Intinya sama: tentukan dulu syaratnya, lalu tentukan apa yang dilakukan kalau syarat itu benar atau salah.
 
## Attribute
 
```java
if (syarat) {
  // ...
} else {
  // ...
}
```
 
## Example
 
### Code snippet 1
 
```java
int doorCode = 1337;
if (doorCode == 1337) {
  System.out.println("Correct code. The door is open.");
} else {
  System.out.println("Wrong code.");
}
```
 
### Code snippet 2
 
```java
int myNum = 10;
if (myNum > 0) {
  System.out.println("Positive");
} else if (myNum < 0) {
  System.out.println("Negative");
} else {
  System.out.println("Zero");
}
```
 
### Code snippet 3
 
```java
int myAge = 25;
if (myAge >= 18) {
  System.out.println("Old enough to vote!");
} else {
  System.out.println("Not old enough.");
}
```
 
### Code snippet 4
 
```java
int myNum = 5;
if (myNum % 2 == 0) {
  System.out.println("Even");
} else {
  System.out.println("Odd");
}
```
 
### Code snippet 5
 
```java
int temperature = 30;
if (temperature < 0) {
  System.out.println("Freezing!");
} else if (temperature < 20) {
  System.out.println("Cool.");
} else {
  System.out.println("Warm.");
}
```
 
## Security and Privacy
 
Kalau percabangan dipakai buat cek hak akses, syaratnya harus teliti. Input dari user dicek dulu, dan kode rahasia jangan ditulis langsung di program.
 
## Technical Summary
 
Urutan syarat perlu diperhatikan supaya hasilnya sesuai.
 
## Specifications
 
Aturannya ada di Java Language Specification.
 
## Compatibility
 
| Lingkungan | Mendukung | Catatan |
|---|---|---|
| Java SE (semua versi) | Ya | Fitur dasar bahasa |
| Android (Java) | Ya | Sintaksnya sama |
 
## Reference
 
- W3Schools. (n.d.). *Java if ... else examples*. https://www.w3schools.com/java/java_conditions_reallife.asp
 
