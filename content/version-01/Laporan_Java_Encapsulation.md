---
date: 2026-12-29
title: Java Encapsulation 
group: Java
sorts: 34
terms: Programing
owner: Muhammad Taqy Asyam 
description: Dokumentasi Java bagian Enkapsulasi . Berisi fitur-fitur/properti yang dimiliki   serta penjelasan dan juga contoh.
---

## General
Arti dari Enkapsulasi adalah untuk memastikan bahwa data "sensitif" disembunyikan dari pengguna. Untuk mencapai hal ini, Anda harus:
- Mendeklarasikan variabel/atribut kelas sebagai private.
- Menyediakan metode get dan set publik untuk mengakses dan memperbarui nilai suatu private variabel.

Private variabel hanya dapat diakses di dalam kelas yang sama (kelas di luar kelas tersebut tidak memiliki akses ke variabel tersebut). Namun, variabel tersebut dapat diakses jika kita menyediakan metode get dan set publik.
Metode tersebut mengembalikan nilai variabel dan set metode tersebut mengatur nilainya. Sintaks untuk keduanya adalah diawali dengan get atau set, diikuti oleh nama variabel, dengan huruf pertama dalam huruf besar:

Mengapa Enkapsulasi?
- Kontrol yang lebih baik terhadap atribut dan metode kelas.
- Atribut kelas dapat dibuat hanya baca (jika Anda hanya menggunakan get metode tersebut), atau hanya tulis (jika Anda hanya menggunakan setmetode tersebut).
- Fleksibel: programmer dapat mengubah satu bagian kode tanpa memengaruhi bagian lainnya.
- Peningkatan keamanan data

## Attribute
- Get        : Mengembalikan nilai variabel.
- Set metode : Mengatur nilainya.

## Example

###  code snipet 1
Kode untuk Getter :

public String getName() {
    return name;
  }
  
###  code snipet 2
Kode untuk Setter
  public void setName(String newName) {
    this.name = newName;
  }
}

###  code snipet 3
Mengakses nama yang ada di bagian private dengan metode getName dan setName :
public class Main {
  public static void main(String[] args) {
    Person myObj = new Person();
    myObj.setName("John");
    System.out.println(myObj.getName());
  }
  
###  code snipet 4
Contoh Kode Penggunaan Set namun angkanya tidak valid (baris ketiga):
Dog myDog = new Dog();
myDog.setAge(4);
myDog.setAge(-3); (umur nya tetap 4,karena -3 bukan angka valid)
System.out.println(myDog.getAge());

###  code snipet 5
Contoh Penggunaan Set namun angkanya valid
myCat.setAge(4);
myCat.setAge(5); (umur nya 5 ,karena 5 angka valid)
System.out.println(myCat.getAge());

## Technical Summary
Contain of information about tecnical things

## Spesifications
Contain of information about technology spesification

## Compability
Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference
list of reference for documentation compilation, Use APA Style of citation
- W3Schools Java Encapsulation : https://www.w3schools.com/java/java_encapsulation.asp 
