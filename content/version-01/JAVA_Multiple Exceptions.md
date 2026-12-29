---
tanggal: 26 Desember 2026
judul: JAVA Multiple Exceptions
kelompok: ""
jenis: 3
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan JAVA Multiple Exceptions beserta contoh kode
---

#### General ####
Multiple Exceptions adalah pendekatan penanganan beberapa jenis kesalahan yang berpotensi muncul dari satu blok try. Pendekatan ini dipakai ketika satu bagian kode dapat gagal karena alasan berbeda misalnya gagal parsing angka sekaligus pembagian nol, atau kesalahan indeks sekaligus kesalahan perhitungan sehingga penanganan dapat dibedakan per jenis error atau digabung bila responsnya sama.

#### Attribute ####
* Subject: Multiple Exceptions (multiple catch dan multi-catch dengan |)
* Language & Platform: Java (multi-catch | diperkenalkan pada Java SE 7)
* Core Keywords & Operators: try, catch, finally, operator | (multi-catch)
* Key Exception Types: NumberFormatException, ArithmeticException, ArrayIndexOutOfBoundsException, NullPointerException, StringIndexOutOfBoundsException, Exception
* Primary Use Cases: Membedakan respons tiap jenis error atau menyatukan penanganan error yang memiliki respons identik

#### Example ####
##### code snipet 1 #####
Dua blok catch terpisah untuk menangani NumberFormatException dan ArithmeticException:
```
public class Contoh1 {
  public static void main(String[] args) {
    try {
      int pembagi = Integer.parseInt("0");
      System.out.println(10 / pembagi);
    } catch (NumberFormatException e) {
      System.out.println("Input harus berupa angka.");
    } catch (ArithmeticException e) {
      System.out.println("Tidak dapat membagi dengan nol.");
    }
  }
}
```

##### code snipet 2 #####
Kombinasi akses elemen array dan operasi pembagian dalam satu blok try:
```
public class Contoh2 {
  public static void main(String[] args) {
    try {
      int[] nilai = {80, 90};
      System.out.println(nilai[3] / 0);
    } catch (ArrayIndexOutOfBoundsException e) {
      System.out.println("Indeks tidak tersedia.");
    } catch (ArithmeticException e) {
      System.out.println("Kesalahan hitung.");
    }
  }
}
```

##### code snipet 3 #####
Menempatkan catch (Exception e) di urutan terakhir setelah exception yang lebih spesifik:
```
public class Contoh3 {
  public static void main(String[] args) {
    try {
      String nama = null;
      System.out.println(nama.length());
    } catch (ArithmeticException e) {
      System.out.println("Kesalahan hitung.");
    } catch (Exception e) {
      System.out.println("Terjadi kesalahan lain.");
    }
  }
}
```

##### code snipet 4 #####
Menggunakan multi-catch (|) untuk menangani beberapa exception dengan pesan yang sama:
```
public class Contoh4 {
  public static void main(String[] args) {
    try {
      int angka = Integer.parseInt("dua");
      System.out.println(100 / angka);
    } catch (NumberFormatException | ArithmeticException e) {
      System.out.println("Angka tidak valid.");
    }
  }
}
```

##### code snipet 5 #####
Menggabungkan multiple catch dengan blok finally untuk operasi string:
```
public class Contoh5 {
  public static void main(String[] args) {
    try {
      String kata = "Java";
      System.out.println(kata.charAt(10));
    } catch (StringIndexOutOfBoundsException e) {
      System.out.println("Posisi karakter tidak tersedia.");
    } catch (NullPointerException e) {
      System.out.println("Teks masih kosong.");
    } finally {
      System.out.println("Program selesai.");
    }
  }
}
```

#### Security and Privacy ####
* Cegah Penangkapan Terlalu Luas Tanpa Kontrol: Menangkap Exception terlalu dini dapat menyembunyikan bug atau kesalahan keamanan tak terduga; selalu letakkan exception spesifik di awal.
* Hindari Kebocoran Informasi Spesifik Error: Samakan pesan error pada multi-catch bila tidak perlu membedakan jenis kegagalan teknis kepada pengguna.
* Jaga Konsistensi Status Aplikasi: Pastikan status data tetap konsisten ketika salah satu operasi di dalam try gagal dan melompati sisa baris di blok tersebut.

#### Technical Summary ####
* First-Match Rule: Jika terjadi exception di try, hanya blok catch pertama yang cocok dengan tipe exception yang dijalankan.
* Urutan Spesifik ke Umum: Exception spesifik harus berada sebelum superclass-nya (Exception); jika superclass diletakkan lebih dulu, akan terjadi compile error (unreachable catch block).
* Multi-Catch (|): Memungkinkan beberapa tipe exception ditangani satu blok catch; tipe-tipe yang digabungkan tidak boleh memiliki relasi subclass/superclass langsung dalam satu |.

#### Spesifications ####
* Versi Minimum Multi-Catch: Java SE 7 (catch (ExA | ExB e)).
* Parameter Multi-Catch: Variabel exception pada multi-catch bersifat implicitly final sehingga tidak dapat di-reassign di dalam blok catch.
*Kombinasi finally: Dapat dikombinasikan dengan satu atau beberapa blok catch untuk penutupan alur eksekusi.

#### Compability ####
|Technology / Feature|Compatibility Status|Notes|
|--------------------|--------------------|-----|
|Java SE 7 dan yang lebih baru|Supported|Mendukung multiple catch berurutan dan sintaks multi-catch (|).|
|Java SE 6 dan sebelumnya|Partially Supported|Mendukung beberapa blok catch terpisah, tetapi belum mendukung multi-catch (|).|
|Java Standard Library (java.lang, java.util)|Supported|Kompatibel dengan seluruh tipe exception bawaan Java.| 

#### Reference ####
W3Schools. (t.t.). Java multiple exceptions. Diakses 26 Desember 2026, dari https://www.w3schools.com/java/java_exceptions_multiple.asp
