---
date: 2026-12-29
title: Java Modifiers & Non Modifier
group: Java
sorts: 33
terms: Programing
owner: Muhammad Taqy Asyam 
description: Dokumentasi Java Bagian Modifiers & Non-Modifier. Berisi fitur-fitur/properti yang dimiliki Java Modifiers, serta penjelasan dan juga contoh.
---

## General:
Modifier adalah kata kunci spesifik yang ada di Java yang dapat kita gunakan untuk mengubah karakteristik variabel, metode,atau kelas dan membatasi cakupannya. 
Untuk kelas , dapat menggunakan salah satu dari keduanya public atau default :

- Public : Kelas ini dapat diakses oleh berbagai kelas yang ada.
- Default : Kelas ini hanya dapat diakses oleh kelas yang berada di paket/kelompok yang sama.

Non-Modifier tidak mengontrol visibilitas (seperti public atau private), tetapi menambahkan fitur lain ke kelas, metode, dan atribut. Pengubah non-akses yang paling umum digunakan adalah final, static, dan abstract.
Untuk kelas , dapat menggunakan:

- Final : Kelas tidak bisa dipengaruhi/diwarisi oleh kelas lain.
- Abstract : Kelas tidak bisa digunakan untuk membuat objek. Untuk mengakses kelas abstrak, kelas harus diwarisi dari kelas lain
  
## Attribute:

Atribut Modifier:
Untuk atribut, metode, dan konstruktor , dapat menggunakan salah satu dari berikut ini:
- Public : Kode nya dapat diakses oleh berbagai kelas yang ada.
- Private : Kode hanya dapat diakses di dalam kelas yang dinyatakan.
- Default : Kode hanya dapat diakses dalam paket yang sama. Tipe ini digunakan ketika pengguna tidak menentukan pengubahan.
- Protected : Kode dapat diakses dalam paket dan sub kelas yang sama.

Atribute Non-Modifier:
- Final : Atribut dan Metode tidak dapat diganti atau diubah.
- Static : Atribut dan Metode adalah milik dari kelas, bukan oleh objek. Artinya semua objek menggunakan atribut static yang sama, dan metode static dapat dipanggil tanpa membuat objek.
- Abstract : Hanya dapat digunakan dalam kelas abstrak, dan hanya dapat digunakan pada metode. Metode tersebut tidak memiliki badan, misalnya `abstract void run( );.  Badan tersebut disediakan oleh subkelas (yang mewarisinya).
- Transient : Atribut dan metode dilewati ketika melakukan serialisasi objek yang mempunyai atribut dan metode.
- Synchronized : Metode hanya dapat diakses oleh satu utas pada satu waktu
- Volatile : Nilai suatu atribut tidak disimpan dalam cache secara lokal per-thread, dan selalu dibaca dari memori utama.
 
## Example
Contain of example of code

###  code snipet 1
Public :
public class Main {
public String fname = "John";
public String lname = "Doe";
public String email = "john@doe.com";
public int age = 24;
}

###  code snipet 2
Private:
public class Main {
  private String fname = "John";
  private String lname = "Doe";
  private String email = "john@doe.com";
  private int age = 24;
  
  public static void main(String[] args) {
    Main myObj = new Main();
    System.out.println("Name: " + myObj.fname + " " + myObj.lname);
    System.out.println("Email: " + myObj.email);
    System.out.println("Age: " + myObj.age);
  }
}

###  code snipet 3
Default :
class Person {
  String fname = "John";
  String lname = "Doe";
  String email = "john@doe.com";
  int age = 24;
  
  public static void main(String[] args) {
    Person myObj = new Person();
    System.out.println("Name: " + myObj.fname + " " + myObj.lname);
    System.out.println("Email: " + myObj.email);
    System.out.println("Age: " + myObj.age);
  }
}

###  code snipet 4
Protected :
Class Person {
  protected String fname = "John";
  protected String lname = "Doe";
  protected String email = "john@doe.com";
  protected int age = 24;
}
class Student extends Person {
  private int graduationYear = 2018;
  public static void main(String[] args) {
    Student myObj = new Student();
    System.out.println("Name: " + myObj.fname + " " + myObj.lname);
    System.out.println("Email: " + myObj.email);
    System.out.println("Age: " + myObj.age);
    System.out.println("Graduation Year: " + myObj.graduationYear);
  }
}

###  code snipet 5
Non Modifier,Abstract :
// abstract class
abstract class Main {
  public String fname = "John";
  public String lname = "Doe";
  public String email = "john@doe.com";
  public int age = 24;
  public abstract void study(); // abstract method 
}
// Subclass (inherit from Person)
class Student extends Main {
  public int graduationYear = 2018;
  public void study() {
    System.out.println("Studying all day long");
  }
}

## Technical Summary
Contain of information about tecnical things

## Spesifications
Contain of information about technology spesification

## Compability
Contain of compability of subject to another technology, using table for this kind of informtion.
Tidak ditemukan kompatibilitas.
## Reference
list of reference for documentation compilation, Use APA Style of citation
- W3Schools Java Modifiers : https://www.w3schools.com/java/java_modifiers.asp
- W3Schools Java Non-Modifiers : https://www.w3schools.com/java/java_non_modifiers.asp


