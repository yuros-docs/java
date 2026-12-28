---
date: 2026-12-26 09:57:00 +0700
title: Java-If-Else
group: Java
sorts: 14
terms: programming
owner: Anggita Nur Azzahra
description: Mengecek syarat baru kalau syarat sebelumnya salah
---
 
## General
 
`else if` dipakai buat mengecek syarat baru kalau syarat sebelumnya `false`.
 
Bayangkan kaya menyaring satu per satu. Syarat pertama dicek dulu, kalau tidak cocok baru lanjut ke syarat berikutnya. `else` di akhir jadi jalan terakhir kalau semuanya tidak cocok.
 
Bentuknya `if`, lalu satu atau beberapa `else if`, lalu `else`. Misalnya ucapan salam bisa dibagi tiga: sebelum jam 12 "Good morning", sebelum jam 18 "Good day", dan selebihnya "Good evening".
 
## Attribute
 
```java
if (syarat1) {
  // syarat1 true
} else if (syarat2) {
  // syarat2 true
} else {
  // semua false
}
```
 
## Example
 
### Code snippet 1
 
```java
int weather = 2; // 1 = hujan, 2 = cerah
if (weather == 1) {
  System.out.println("Bring an umbrella.");
} else if (weather == 2) {
  System.out.println("Wear sunglasses.");
} else {
  System.out.println("Just go outside.");
}
```
 
### Code snippet 2
 
```java
int time = 16;
if (time < 12) {
  System.out.println("Good morning.");
} else if (time < 18) {
  System.out.println("Good day.");
} else {
  System.out.println("Good evening.");
}
```
 
### Code snippet 3
 
```java
int time = 22;
if (time < 12) {
  System.out.println("Good morning.");
} else if (time < 18) {
  System.out.println("Good day.");
} else {
  System.out.println("Good evening.");
}
```
 
### Code snippet 4
 
```java
int num = 0;
if (num > 0) {
  System.out.println("Positive");
} else if (num < 0) {
  System.out.println("Negative");
} else {
  System.out.println("Zero");
}
```
 
### Code snippet 5
 
```java
int score = 82;
if (score >= 90) {
  System.out.println("A");
} else if (score >= 80) {
  System.out.println("B");
} else {
  System.out.println("C");
}
```
 
## Security and Privacy
 
Kalau percabangan dipakai buat cek hak akses, syaratnya harus teliti. Input dari user dicek dulu, dan kode rahasia jangan ditulis langsung di program.
 
## Technical Summary
 
Syarat dicek dari atas, dan cuma blok pertama yang benar yang dijalankan.
 
## Specifications
 
Aturannya ada di Java Language Specification.
 
## Compatibility
 
| Lingkungan | Mendukung | Catatan |
|---|---|---|
| Java SE (semua versi) | Ya | Fitur dasar bahasa |
| Android (Java) | Ya | Sintaksnya sama |
 
## Reference
 
- W3Schools. (n.d.). *Java else if*. https://www.w3schools.com/java/java_conditions_elseif.asp
 
