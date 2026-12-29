---
tanggal: 26 Desember 2026
judul: JAVA Exceptions
kelompok: ""
jenis: 3
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan JAVA Exceptions beserta contoh kode
---

#### General ####
Java Exceptions merupakan mekanisme penanganan kejadian tidak normal (*abnormal events*) yang terjadi saat program Java berjalan (*runtime*), seperti pembagian dengan nol, akses indeks array di luar batas, objek bernilai `null`, atau konversi teks ke angka yang gagal. Tanpa penanganan exception, program akan berhenti mendadak dan menampilkan pesan kesalahan. Dengan kata kunci `try`, `catch`, `finally`, dan `throw`, program dapat menangkap kesalahan, melakukan validasi, serta menjaga alur eksekusi tetap terkendali.

#### Attribute ####

* **Subject:** Java Exceptions (`try`, `catch`, `finally`, `throw`)
* **Language & Platform:** Java (Java SE)
* **Core Keywords:** `try`, `catch`, `finally`, `throw`
* **Key Classes:** `java.lang.Throwable`, `java.lang.Exception`, `java.lang.RuntimeException`, `java.lang.ArithmeticException`, `java.lang.ArrayIndexOutOfBoundsException`, `java.lang.NullPointerException`, `java.lang.NumberFormatException`, `java.lang.IllegalArgumentException`
* **Primary Use Cases:** Menangani error saat runtime, validasi nilai input, dan menjalankan kode pembersihan/penutup di `finally`

#### Example ####

##### code snipet 1 #####
Menangani `ArithmeticException` saat terjadi pembagian dengan nol menggunakan `try` dan `catch`:

```
java
public class Contoh1 {
  public static void main(String[] args) {
    try {
      int hasil = 10 / 0;
      System.out.println(hasil);
    } catch (ArithmeticException e) {
      System.out.println("Tidak dapat membagi dengan nol.");
    }
  }
}
```

##### code snipet 2 #####
Menangani ArrayIndexOutOfBoundsException ketika mengakses indeks array yang tidak tersedia:
```
public class Contoh2 {
  public static void main(String[] args) {
    try {
      String[] buah = {"Apel", "Jeruk", "Mangga"};
      System.out.println(buah[5]);
    } catch (ArrayIndexOutOfBoundsException e) {
      System.out.println("Indeks tidak tersedia.");
    }
  }
}
```

##### code snipet 3 #####
Menangani NullPointerException saat mengakses method atau properti pada objek null:
```
public class Contoh3 {
  public static void main(String[] args) {
    try {
      String nama = null;
      System.out.println(nama.length());
    } catch (NullPointerException e) {
      System.out.println("Nama belum diisi.");
    }
  }
}
```

##### code snipet 4 #####
Menangani NumberFormatException saat mengonversi teks non-numerik menjadi integer dengan blok finally:
```
public class Contoh4 {
  public static void main(String[] args) {
    try {
      int angka = Integer.parseInt("abc");
      System.out.println(angka);
    } catch (NumberFormatException e) {
      System.out.println("Teks tidak dapat diubah menjadi angka.");
    } finally {
      System.out.println("Proses selesai.");
    }
  }
}
```

##### code snipet 5 #####
Memunculkan exception secara sengaja menggunakan throw untuk validasi rentang nilai:
```
public class Contoh5 {
  static void cekNilai(int nilai) {
    if (nilai < 0 || nilai > 100) {
      throw new IllegalArgumentException("Nilai harus 0 sampai 100.");
    }
    System.out.println("Nilai valid.");
  }

  public static void main(String[] args) {
    try {
      cekNilai(120);
    } catch (IllegalArgumentException e) {
      System.out.println(e.getMessage());
    }
  }
}
```

#### Security and Privacy ####
* Hindari Eksposur Detail Internal: Jangan menampilkan stack trace mentah atau informasi struktur internal sistem kepada pengguna akhir; gunakan pesan error yang aman dan informatif.
* Validasi Input di Awal: Gunakan pengecekan kondisi dan throw (seperti IllegalArgumentException) untuk menolak nilai di luar batas sebelum diproses lebih lanjut.
* Pencatatan Log yang Terkendali: Simpan detail exception pada log aplikasi secara aman tanpa mencatat data sensitif (seperti kredensial atau data pribadi).

#### Technical Summary ####
* Alur try-catch: Blok try berisi kode berisiko; jika terjadi exception, eksekusi di dalam try berhenti pada baris tersebut dan lompat ke blok catch yang sesuai.
* Blok finally: Selalu dieksekusi setelah try dan catch, baik ketika exception terjadi maupun tidak.
* Kata Kunci throw: Digunakan untuk melempar objek Throwable/Exception secara eksplisit saat kondisi tertentu terpenuhi.

#### Spesifications ####
* Versi Java: Didukung penuh di seluruh versi standar Java SE.
* Hierarki Exception: ArithmeticException, ArrayIndexOutOfBoundsException, NullPointerException, NumberFormatException, dan IllegalArgumentException berada di bawah RuntimeException (unchecked exception).
* Penanganan Pesan: Objek exception menyediakan method seperti getMessage() untuk mengambil pesan kesalahan.

#### Compability ####
|Technology / Feature|Compatibility Status|Notes|
|--------------------|--------------------|-----|
|Java SE (Semua Versi)|Supported|Fitur inti try, catch, finally, dan throw tersedia sejak awal Java.|
|JVM-based Languages (Kotlin, Scala, Groovy)|Supported|Berinteroperasi dengan exception Java melalui mekanisme exception/JVM masing-masing.|
|Spring / Jakarta EE / Android|Supported|Digunakan luas pada lapisan validasi, service, dan controller aplikasi Java.|

#### Reference ####
W3Schools. (t.t.). Java exceptions - Try...catch. Diakses 26 Desember 2026, dari https://www.w3schools.com/java/java_try_catch.asp
