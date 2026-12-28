---
date: 2026-12-26 11:44:00 +0700
title: java-nested-if
group: java
sorts: 14
terms: programming
owner: Anggita Nur Azzahra
description: if di dalam if
---
 
## General
 
Nested if itu adalah if di dalam if. dimana syarat kedua baru dicek kalau syarat pertama benar.

Contohnya cek umur dulu, baru cek kewarganegaraan. Kalau umurnya belum cukup, pengecekan kedua tidak perlu dilakukan sama sekali.

Bentuknya if luar yang di dalamnya ada if lagi. Contoh di dunia nyata, seseorang bisa memilih kalau umurnya cukup dan dia warga negara. if dalam juga boleh punya else sendiri.

## Attribute
 
```java
if (syarat1) {
  if (syarat2) {
    // dua-duanya true
  }
}
```
 
## Example
 
### Code snippet 1
 
```java
int x = 15;
int y = 25;
if (x > 10) {
  if (y > 20) {
    System.out.println("Both are true");
  }
}
```
 
### Code snippet 2
 
```java
int age = 20;
boolean isCitizen = true;
if (age >= 18) {
  if (isCitizen) {
    System.out.println("You can vote!");
  }
}
```
 
### Code snippet 3
 
```java
int age = 20;
boolean isCitizen = false;
if (age >= 18) {
  if (isCitizen) {
    System.out.println("You can vote!");
  } else {
    System.out.println("You must be a citizen.");
  }
}
```
 
### Code snippet 4
 
```java
boolean hasKey = true;
int coins = 50;
if (hasKey) {
  System.out.println("You open the door.");
  if (coins >= 100) {
    System.out.println("You buy the sword!");
  }
}
```
 
### Code snippet 5
 
```java
boolean isLoggedIn = true;
boolean isAdmin = false;
if (isLoggedIn) {
  if (isAdmin) {
    System.out.println("Admin page");
  } else {
    System.out.println("User page");
  }
}
```
 
## Security and Privacy
 
Kalau percabangan dipakai buat cek hak akses, syaratnya harus teliti. Input dari user dicek dulu, dan kode rahasia jangan ditulis langsung di program.
 
## Technical Summary
 
Boleh ditumpuk beberapa lapis, tapi kalau terlalu dalam kodenya susah dibaca.
 
## Specifications
 
Aturannya ada di Java Language Specification.
 
## Compatibility
 
| Lingkungan | Mendukung | Catatan |
|---|---|---|
| Java SE (semua versi) | Ya | Fitur dasar bahasa |
| Android (Java) | Ya | Sintaksnya sama |
 
## Reference
 
- W3Schools. (n.d.). *Java nested if*. https://www.w3schools.com/java/java_conditions_nested.asp
 
