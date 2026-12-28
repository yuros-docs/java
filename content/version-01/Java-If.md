---
date: 2026-12-26 08:06:00 +0700
title: Java-If
group: Java
sorts: 14
terms: programming
owner: Anggita Nur Azzahra
description: Menjalankan kode kalau syaratnya benar
---

## General
 
`if` dipakai buat menjalankan kode kalau syaratnya `true`. Kalau `false`, kodenya dilewati.
 
Alurnya begini: program mengecek syarat di dalam kurung. Kalau `true`, isi kurung kurawal dijalankan. Kalau `false`, isinya dilompati dan program lanjut ke baris setelahnya.
 
Syarat di `if` bisa berupa perbandingan seperti `x > y` atau variabel `boolean` seperti `isLightOn`. Kata `if` harus huruf kecil. Kalau isinya cuma satu baris, kurung kurawal boleh tidak ditulis, tapi baris berikutnya tidak ikut `if`, jadi lebih aman selalu pakai kurung.

## Attribute
 
```java
if (syarat) {
  // jalan kalau syarat true
}
```
 
## Example
 
### Code snippet 1
 
```java
if (20 > 18) {
  System.out.println("20 is greater than 18");
}
```
 
### Code snippet 2
 
```java
int x = 20;
int y = 18;
if (x > y) {
  System.out.println("x is greater than y");
}
```
 
### Code snippet 3
 
```java
int x = 20;
int y = 20;
if (x == y) {
  System.out.println("x is equal to y");
}
```
 
### Code snippet 4
 
```java
boolean isLightOn = true;
if (isLightOn) {
  System.out.println("The light is on.");
}
```
 
### Code snippet 5
 
```java
int x = 20;
int y = 18;
if (x > y) {
  System.out.println("x is greater than y");
  System.out.println("Both lines are part of the if");
}
```
 
## Security and Privacy
 
Kalau percabangan dipakai buat cek hak akses, syaratnya harus teliti. Input dari user dicek dulu, dan kode rahasia jangan ditulis langsung di program.
 
## Technical Summary
 
Kata `if` harus huruf kecil. Tanpa kurung kurawal, cuma satu baris pertama yang ikut `if`, jadi lebih aman kurungnya tetap ditulis.
 
## Specifications
 
Aturannya ada di Java Language Specification.
 
## Compatibility
 
| Lingkungan | Mendukung | Catatan |
|---|---|---|
| Java SE (semua versi) | Ya | Fitur dasar bahasa |
| Android (Java) | Ya | Sintaksnya sama |
 
## Reference
 
- W3Schools. (n.d.). *Java if*. https://www.w3schools.com/java/java_conditions.asp
 
