---
date: 2026-12-29T09:00:00+07:00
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

###  [Snipet 1 : Kode untuk Getter]
```
public String getName() {
    return name;
  }
  ```
  
###  [Snipet 2 : Kode untuk Setter]

```
  public void setName(String newName) {
    this.name = newName;
  }
```

###  [Snipet 3 : Mengakses nama yang ada di bagian private dengan metode getName dan setName :
```
public class Main {]

  public static void main(String[] args) {
    Person myObj = new Person();
    myObj.setName("John");
    System.out.println(myObj.getName());
  }
  ```
  
###  [Snipet 4 : Penggunaan Set namun angkanya tidak valid]
```
Dog myDog = new Dog();
myDog.setAge(4);
myDog.setAge(-3); (umur nya tetap 4,karena -3 bukan angka valid)
System.out.println(myDog.getAge());
```

###  [Snipet 5 : Penggunaan Set namun angkanya valid]
```
myCat.setAge(4);
myCat.setAge(5); (umur nya 5 ,karena 5 angka valid)
System.out.println(myCat.getAge());
```

## Security and Privacy
Terapkan defense in depth: Kombinasikan batasan modul (JPMS), konfigurasi serialisasi/DTO eksplisit, masking saat logging, dan kontrol akses di lapisan aplikasi/jaringan. Karena Enkapsulasi di level bahasa membantu mencegah bug dan penyalahgunaan tidak sengaja. bukan menggantikan autentikasi, otorisasi, enkripsi, atau isolasi proses. Sehingga perlu menerapkan defense in depth.

## Technical Summary
-

## Spesifications
- The Java Languange Specification
## Compability

| Versi | Dukungan | Keterangan|
| ----------- | ----------- | ----------- |
| Kotlin 1.6+ (JVM)| Didukung  | Enkapsulasi didukung sejak versi tersebut |

## Reference
- W3Schools. (2026). Java Encapsulation. https://www.w3schools.com/java/java_encapsulation.asp 
- Oracle. (2024). The Java Languange Specification https://docs.oracle.com/javase/specs/jls/se22/html/index.html
