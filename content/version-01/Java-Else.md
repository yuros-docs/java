---
date: 2026-12-27 08:55:00 +0700
title: Java-Else
group: Java
sorts: 14
terms: programming
owner: Anggita Nur Azzahra
description: Menjalankan kode kalau syarat if salah
---
 
## General
 
`else` dipakai buat menjalankan kode kalau syarat di `if` hasilnya `false`.
 
Dengan `else`, selalu ada satu dari dua blok yang jalan, tidak mungkin dua-duanya. Cocok untuk pilihan seperti lulus atau tidak lulus.
 
Bentuknya `if (syarat) { ... } else { ... }`. Blok `if` jalan kalau syaratnya `true`, dan blok `else` jalan kalau `false`. Misalnya kalau `time` lebih kecil dari 18 dicetak "Good day", selain itu "Good evening".
 
## Attribute
 
```java
if (syarat) {
  // jalan kalau true
} else {
  // jalan kalau false
}
```
- if: jika
- else: jalan yg lain
## Example
 
### Code snippet 1
 
```java
boolean isRaining = false;
if (isRaining) {
  System.out.println("Bring an umbrella!");
} else {
  System.out.println("No rain today.");
}
```
 
### Code snippet 2
 
```java
int time = 20;
if (time < 18) {
  System.out.println("Good day.");
} else {
  System.out.println("Good evening.");
}
```
 
### Code snippet 3
 
```java
int age = 16;
if (age >= 18) {
  System.out.println("Adult");
} else {
  System.out.println("Not an adult");
}
```
 
### Code snippet 4
 
```java
int score = 80;
if (score >= 75) {
  System.out.println("Pass");
} else {
  System.out.println("Fail");
}
```
 
### Code snippet 5
 
```java
int num = -3;
if (num >= 0) {
  System.out.println("Not negative");
} else {
  System.out.println("Negative");
}
```
 
## Security and Privacy
 
Kalau percabangan dipakai buat cek hak akses, syaratnya harus teliti. Input dari user dicek dulu, dan kode rahasia jangan ditulis langsung di program.
 
## Technical Summary
 
`else` tidak punya syarat sendiri. Jangan taruh titik koma setelah `if (syarat)`.
 
## Specifications
 
Aturannya ada di Java Language Specification.
 
## Compatibility
 
| Lingkungan | Mendukung | Catatan |
|---|---|---|
| Java SE (semua versi) | Ya | Fitur dasar bahasa |
| Android (Java) | Ya | Sintaksnya sama |
 
## Reference
 
- W3Schools. (n.d.). *Java else*. https://www.w3schools.com/java/java_conditions_else.asp
 
