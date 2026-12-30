---
date: 2026-12-28T22:24:35+07:00
title: java-short-hand-if-else
group: java
sorts: 14
terms: programming
owner: Anggita Nur Azzahra
description: Versi singkat if...else
---
 
## General
 
jadi Ternary operator itu versi singkat if...else, biasanya untuk pilihan yang sederhana.

Disebut ternary karena ada tiga bagian: syarat, nilai kalau benar, dan nilai kalau salah. Tanda ? memisahkan syarat, tanda : memisahkan dua pilihan nilainya.

Bentuknya variabel = (syarat) ? nilaiJikaTrue : nilaiJikaFalse;. Ini bisa menggantikan if...else sederhana yang beberapa baris jadi satu baris. Hasilnya juga bisa langsung dicetak di System.out.println().

## Attribute
 
```java
variabel = (syarat) ? nilaiJikaTrue : nilaiJikaFalse;
```
 
## Example
 
### Code snippet 1
 
```java
int time = 20;
String result = (time < 18) ? "Good day." : "Good evening.";
System.out.println(result);
```
 
### Code snippet 2
 
```java
int time = 20;
System.out.println((time < 18) ? "Good day." : "Good evening.");
```
 
### Code snippet 3
 
```java
int time = 22;
String message = (time < 12) ? "Good morning."
               : (time < 18) ? "Good afternoon."
               : "Good evening.";
System.out.println(message);
```
 
### Code snippet 4
 
```java
int score = 95;
String grade = (score >= 75) ? "Pass" : "Fail";
System.out.println(grade);
```
 
### Code snippet 5
 
```java
int a = 8;
int b = 3;
int max = (a > b) ? a : b;
System.out.println(max);
```
 
## Security and Privacy
 
Kalau percabangan dipakai buat cek hak akses, syaratnya harus teliti. Input dari user dicek dulu, dan kode rahasia jangan ditulis langsung di program.
 
## Technical Summary
 
Ternary bisa ditumpuk, tapi jadi susah dibaca. Kalau logikanya panjang, pakai `if...else` biasa.
 
## Specifications
 
Aturannya ada di Java Language Specification.
 
## Compatibility
 
| Lingkungan | Mendukung | Catatan |
|---|---|---|
| Java SE (semua versi) | Ya | Fitur dasar bahasa |
| Android (Java) | Ya | Sintaksnya sama |
 
## Reference
 
- W3Schools. (n.d.). *Java short hand if...else (ternary operator)*. https://www.w3schools.com/java/java_conditions_shorthand.asp
 
