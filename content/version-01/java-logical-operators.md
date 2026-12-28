---
date: 2026-12-26 12:56:00 +0700
title: java-logical-operators
group: java
sorts: 14
terms: programming
owner: Anggita Nur Azzahra
description: Menggabungkan atau membalik syarat
---
 
## General
 
Operator logika dipakai buat menggabungkan atau membalik syarat di dalam if.

Jadi beberapa syarat bisa diperiksa dalam satu if, tidak perlu bikin if bertumpuk. Contohnya boleh akses kalau sudah login dan punya hak.

Ada tiga operatornya: && (AND), || (OR), dan ! (NOT). Ketiganya bisa dipakai di if, else if, dan digabung pakai tanda kurung, misalnya untuk mengatur siapa saja yang boleh masuk ke sebuah sistem.
 
## Attribute
 
| Operator | Arti |
|---|---|
| `&&` | Semua syarat harus benar |
| `\|\|` | Cukup salah satu benar |
| `!` | Membalik hasil |
 
## Example
 
### Code snippet 1
 
```java
int a = 200, b = 33, c = 500;
if (a > b && c > a) {
  System.out.println("Both conditions are true");
}
```
 
### Code snippet 2
 
```java
int a = 200, b = 33, c = 500;
if (a > b || a > c) {
  System.out.println("At least one condition is true");
}
```
 
### Code snippet 3
 
```java
int a = 33, b = 200;
if (!(a > b)) {
  System.out.println("a is NOT greater than b");
}
```
 
### Code snippet 4
 
```java
int age = 15;
boolean withParent = true;
if (age >= 18 || withParent) {
  System.out.println("Enjoy the movie!");
}
```
 
### Code snippet 5
 
```java
boolean isLoggedIn = true;
boolean isAdmin = false;
int level = 3; // 1 = tertinggi
if (isLoggedIn && (isAdmin || level <= 2)) {
  System.out.println("Access granted");
} else {
  System.out.println("Access denied");
}
```
 
## Security and Privacy
 
Kalau percabangan dipakai buat cek hak akses, syaratnya harus teliti. Input dari user dicek dulu, dan kode rahasia jangan ditulis langsung di program.
 
## Technical Summary
 
`&&` dan `||` berhenti mengecek kalau hasilnya sudah ketahuan. Tanda kurung membantu memperjelas urutan.
 
## Specifications
 
Aturannya ada di Java Language Specification.
 
## Compatibility
 
| Lingkungan | Mendukung | Catatan |
|---|---|---|
| Java SE (semua versi) | Ya | Fitur dasar bahasa |
| Android (Java) | Ya | Sintaksnya sama |
 
## Reference
 
- W3Schools. (n.d.). *Java logical operators in conditions*. https://www.w3schools.com/java/java_conditions_logical.asp
 
