---
date: 2026-12-27
title: Java Constructors dan Java this Keyword
group: Java
sorts: 3
terms: Constructor, Keyword
owner: Refa Medina
description: Dokumentasi 5 contoh dari Java Constructors dan Java this Keyword
---

## General
Java Constructor digunakan untuk menginisialisasi atau memberikan nilai awal pada objek ketika objek dari suatu class dibuat.

Java this Keyword digunakan untuk merujuk pada objek saat ini di dalam method atau constructor.

## Attribute
Constructor Parameters: Parameter yang digunakan untuk memberikan nilai awal pada atribut objek.

Class Attributes: Variabel dalam class yang menyimpan data atau karakteristik objek.

Object Creation: Proses pembuatan objek menggunakan keyword yang akan memanggil constructor.

Parameter: Variabel yang menerima nilai ketika constructor dipanggil.

this Keyword: Keyword yang merujuk pada objek saat ini.

this.x: Digunakan untuk mengakses atribut class ketika nama atribut sama dengan nama parameter.

this(): Digunakan untuk memanggil constructor lain dalam class yang sama.

Current Object: Objek yang sedang dirujuk atau digunakan oleh keyword.

## Example
###  Contoh 1
public class Mahasiswa {
 
    String nama;

    public Mahasiswa() {
  
        nama = "Andi";
 
    }

    public static void main(String[] args) {
      
        Mahasiswa mhs = new Mahasiswa();
       
        System.out.println(mhs.nama);
   
    }

}

###  Contoh 2
public class Mahasiswa {
  
    String nama;

    public Mahasiswa(String namaBaru) {
       
        nama = namaBaru;
   
    }

    public static void main(String[] args) {
       
        Mahasiswa mhs = new Mahasiswa("Budi");
       
        System.out.println(mhs.nama);
   
    }

}

###  Contoh 3
public class Mahasiswa {
   
    String nama;
   
    int umur;

    public Mahasiswa(String namaBaru, int umurBaru) {
       
        nama = namaBaru;
       
        umur = umurBaru;
   
    }

    public static void main(String[] args) {
      
        Mahasiswa mhs = new Mahasiswa("Siti", 20);
       
        System.out.println(mhs.nama);
       
        System.out.println(mhs.umur);
  
    }

}

###  Contoh 4
public class Mahasiswa {
  
    String nama;

    public Mahasiswa(String nama) {
      
        this.nama = nama;
  
    }

    public static void main(String[] args) {
      
        Mahasiswa mhs = new Mahasiswa("Rina");
       
        System.out.println(mhs.nama);
   
    }

}

###  Contoh 5
public class Mahasiswa {
   
    String nama;
   
    int umur;

    public Mahasiswa(String nama) {
       
        this(nama, 18);
   
    }

    public Mahasiswa(String nama, int umur) {
        
        this.nama = nama;
       
        this.umur = umur;
   
    }

    public static void main(String[] args) {
       
        Mahasiswa mhs = new Mahasiswa("Dina");
       
        System.out.println(mhs.nama);
       
        System.out.println(mhs.umur);
  
    }

}

## Security and Privacy
Penggunaannya tetap perlu memperhatikan pengelolaan data dalam objek. Dan data pribadi atau informasi sensitif sebaiknya tidak ditampilkan sembarangan melalui program.

## Technical Summary
Constructor digunakan untuk menginisialisasi objek.

this digunakan untuk mengakses atribut dan memanggil constructor lain dalam class yang sama.

## Spesifications
Fitur dasar Java Constructors dan Java this Keyword dalam pemrograman Java berbasis Object-Oriented Programming (OOP).

## Compability
Java Development Kit, Java Runtime Environment, IDE Java.

## Reference
W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com/
