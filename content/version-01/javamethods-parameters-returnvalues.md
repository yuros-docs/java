---
date: 2026-12-26T20:00:00+07:00
title: "Java Methods, Parameters, dan Return Values"
group: "Java"
sorts: 20, 22, 23
terms: "programing"
owner: puja rahma andini
description: "Dokumentasi dasar pembuatan dan pemanggilan metode di Java, penggunaan parameter serta argumen, percabangan di dalam metode, dan nilai kembalian (return values) "
---

## General
Ringkasan Java Methods:
blok kode yang hanya dijalankan ketika dipanggil. Anda dapat mengirimkan data, yang dikenal sebagai parameter, ke dalam suatu metode. Metode digunakan untuk melakukan tindakan tertentu, dan metode juga dikenal sebagai fungsi. metode harus dideklarasikan di dalam sebuah kelas. Metode didefinisikan dengan nama metode, diikuti oleh tanda kurung () . Java menyediakan beberapa metode yang sudah ditentukan sebelumnya, seperti System.out.println(), tetapi Anda juga dapat membuat metode sendiri untuk melakukan tindakan tertentu. Untuk memanggil sebuah metode di Java, tulis nama metode tersebut diikuti dengan dua tanda kurung () dan titik koma;

Ringkasan Java Method Parameters:
Parameter ditentukan setelah nama metode, di dalam tanda kurung. Anda dapat menambahkan parameter sebanyak yang Anda inginkan, cukup pisahkan dengan koma. Ketika sebuah parameter diteruskan ke suatu metode, parameter tersebut disebut argumen.
metode if else: penggunaan pernyataan if else ini di dalam metode adalah hal yang umum.
Return Values: kata kunci void menunjukan bahwa metode tersebut tidak boleh mengembalikan nilai. Jika Anda ingin metode tersebut mengembalikan nilai, Anda dapat menggunakan tipe data primitif (seperti int, char, dll.) sebagai pengganti void, dan menggunakan return kata kunci di dalam metode.

## Attribute
Topik: Java Core / Methods, Parameters, & Return Values
Cakupan: Gabungan materi metode dasar, parameter, if...else, dan return (5 contoh kode dari materi acuan)

## Example

### contoh 1 Di dalam main, panggil myMethod()
```public class Main {
  static void myMethod() {
    System.out.println("I just got executed!");
  }

  public static void main(String[] args) {
    myMethod();
  }
}
```

### contoh 2 Suatu metode dipanggil beberapa kali.
```public class Main {
  static void myMethod() {
    System.out.println("I just got executed!");
  }

  public static void main(String[] args) {
    myMethod();
    myMethod();
    myMethod();
  }
}
```
###  Contoh 3: metode yang menerima parameter Stringbernama fname
```public class Main {
  static void myMethod(String fname) {
    System.out.println(fname + " Refsnes");
  }

  public static void main(String[] args) {
    myMethod("Liam");
    myMethod("Jenny");
    myMethod("Anja");
  }
} 
```
###  Contoh 4: parameter diteruskan ke suatu metode
```public class Main {
  static void myMethod(String fname, int age) {
    System.out.println(fname + " is " + age);
  }

  public static void main(String[] args) {
    myMethod("Liam", 5);
    myMethod("Jenny", 8);
    myMethod("Anja", 31);
  }
}
```
###  Contoh 5: mengembalikan jumlah dari dua parameter suatu metode
```public class Main {
  static int myMethod(int x, int y) {
    return x + y;
  }

  public static void main(String[] args) {
    System.out.println(myMethod(5, 3));
  }
}
```
## Security and Privacy
Pada contoh latihan ini tidak ada dampak privasi karena seluruh argumen bersifat statis dan tidak memproses data pengguna nyata.

## Technical Summary
Secara teknis, pemanggilan metode static diikat ke kelas pada compile/class-loading time tanpa alokasi instans objek, sementara nilai return bertipe primitif seperti int diteruskan kembali ke frame pemanggil sesuai method signature dan tipe yang dideklarasikan.

## Spesifications
Dokumentasi ini mengacu pada sintaks dasar Java SE (deklarasi kelas Main, metode static, tipe void dan int, kontrol if...else serta for) tanpa spesifikasi perangkat keras atau pustaka tambahan.

## Compability

| Lingkungan / Versi | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Java SE 8+ (LTS) | Didukung penuh | *Method*, parameter, `return`, dan *overloading* tidak berubah |
| Java SE 17 / 21 (LTS) | Didukung penuh | Kompatibel tanpa perubahan pada contoh kode |
| `javac` / Maven / Gradle | Didukung penuh | Dapat dikompilasi dengan *toolchain* Java standar |

## Reference
- W3Schools. (n.d.). Java Methods. W3Schools.
- W3Schools. (n.d.). Java Method Parameters. W3Schools.
- W3Schools. (n.d.). Java Method Return Values. W3Schools.
