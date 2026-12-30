---
date: 2026-12-24T09:00:00+07:00
title: "Java Packages/API"
group: "Java"
sorts: 35
terms: "programing"
owner: Muhamad Zulfi Alfa Rhizzi
description: "Penjelasan umum, contoh penerapan, keamanan, dan kompatibilitas Java Packages/API"
---

## General
Package di Java itu ibarat folder buat ngelompokkin class yang saling nyambung biar kode rapi dan tidak bentrok, terus gampang dicari pas ada error. Ada dua jenis utamanya: 
- built-in package (bawaan Java API)
- user-defined package (folder buatan kita sendiri)

Gunanya buat manggil isinya kita pakai import, sedangkan buat bikin folder package sendiri kita pakai package di paling atas file lalu dicompile dengan javac -d .

## Attribute
| Komponen | Jenis | Peran dalam dokumentasi | Keterangan |
|---|----|-----|------|
| `package` | `package mypack;` | Nentuin letak folder package di file .java | Tulis di baris paling atas dan pakai huruf kecil |
| `import` | `import java.util.Scanner;` | Ngambil class dari package lain | Hindari * kalau cuma butuh satu class aja |
| `-d` | `javac -d . File.java` | Ngatur tujuan folder hasil compilean | Tanda . berarti folder aktif sekarang |
| `System.in` | Argumen Scanner | Sumber input dari keyboard di terminal | Tutup scanner kalau udah selesai dipakai |

## Example
### Code snippet 1
```
import java.util.Scanner;

public class Main {
  public static void main(String[] args) {
    Scanner input = new Scanner(System.in);
    System.out.print("Masukkan nama: ");
    String nama = input.nextLine();
    System.out.println("Halo, " + nama);
    input.close();
  }
}
```
Di contoh 1 ini kita cuma ngambil satu alat (Scanner) dari folder java.util buat baca ketikan pengguna di terminal, lalu menampilkannya lagi dengan sapaan.
### Code snippet 2
```
import java.util.*;

public class Main {
  public static void main(String[] args) {
    Random acak = new Random();
    int angka = acak.nextInt(10) + 1;
    System.out.println("Angka acak: " + angka);
  }
}
```
Di contoh 2 ini tanda bintang (*) artinya bawa semua isi folder java.util sekaligus, jadi random bisa langsung dipakai tidak perlu nulis baris import tambahan lagi.
### Code snippet 3
```
import java.time.LocalDate;

public class Main {
  public static void main(String[] args) {
    LocalDate hariIni = LocalDate.now();
    System.out.println("Tanggal hari ini: " + hariIni);
  }
}
```
Di contoh 3 ini kita kita tinggal manggil LocalDate.now() dari built-in package Java buat langsung dapat tanggal hari ini.
### Code snippet 4
```
package pustaka;

public class Koleksi {
  public static void info() {
    System.out.println("Paket pustaka siap dipakai.");
  }
}
```
Di contoh 4 ini kita bikin baris package pustaka dimana kita taruh class Koleksi ke dalam "folder" yang namanya pustaka (huruf kecil semua biar rapi dan enggak ketuker sama nama class).
### Code snippet 5
```
import pustaka.Koleksi;

public class Main {
  public static void main(String[] args) {
    Koleksi.info();
  }
}
```
Di contoh 5 ini kita nunjukkin cara untuk compile dan menjalankannya di terminal/PowerShell yaitu, pakai perintah javac -d . pustaka/Koleksi.java Main.java biar struktur foldernya pas, habis itu kita jalanin java Main untuk melihat output-nya. 

## Security and Privacy
- Jangan asal pakai import * di proyek besar karena bisa bikin class yang tidak sengaja kepanggil atau tabrakan bagian nama.
- Cek dulu izin aksesnya public atau default sebelum menaruh class ke dalam package biar data internal tidak gampang diakses lintas folder.
- Jangan ikut mencetak input pengguna atau data sensitif ke log/terminal kalau program dipakai orang lain.

## Technical Summary
Di Java, struktur package terikat langsung ke susunan folder dan classpath saat compile maupun runtime. Saat javac -d . dirunning, compiler menaruh file .class ke subfolder yang cocok sama nama package, terus JVM mencarinya sesuai urutan classpath yang diberikan.

## Spesifications
- Deklarasi package ditulis sebelum import dan class.
- Import satu class pakai nama lengkapnya, import seluruh class dalam package pakai *.
- Package java.lang otomatis ter-import.
- Struktur folder mengikuti nama package.

## Compability
| Sistem/Database | Status | Catatan singkat |
|--- |--- |--- |
| JDK (CLI / PowerShell) | Tersedia | Mendukung penuh package, import, dan javac -d |
| IDE (VS Code / IntelliJ / Eclipse) | Tersedia | Struktur folder package biasanya dibuatkan otomatis |
| JShell | Terbatas | Cocok buat coba import cepat, kurang pas buat multi-folder |

## Reference
- ref 1: W3Schools. (n.d.). Java packages & API. W3Schools Online Web Tutorials. https://www.w3schools.com/java/java_packages.asp
