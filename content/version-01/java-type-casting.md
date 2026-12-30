- - -
### date  : 26-12-27T09:00:00+07:00
### Title : Java Type Casting
### group : Java
### Sorts : 1
### Terms : Java, Type Casting
### Owner : Naura Poppy Kirana
### Description : Dokumentasi mengenain konversi tipe data (Type Casting) dan operator dalam java, meliputi Arithmetic,Assignment, Comparison, Logical, dan Operator Precedence
- - -

# JAVA TYPE CASTING
## General
### Definisi
Type Casting adalah proses mengubah suatu tipe data ke tipe data lainnya. Contohnya, mengubah tipe data int menjadi double.
Dalam bahasa Java, terdapat dua jenis Type Casting, yaitu:
1. Widening Casting (Otomatis), yaitu proses mengubah tipe data yang ukurannya lebih kecil menjadi tipe data yang ukurannya lebih besar.
   
   Urutannya:
   byte -> short -> char -> int -> long -> float -> double
2. Narrowing Casting (Manual), yaitu proses mengubah tipe data yang ukurannya lebih besar menjadi tipe data yang ukurannya lebih kecil.

   Urutannya:
   2. double -> float -> long -> int -> char -> short -> byte

### WIDENING CASTING
Widening Casting adalah proses mengubah tipe data yang ukurannya lebih kecil menjadi tipe data yang ukurannya lebih besar secara otomatis oleh Java.

Proses ini dapat dilakukan secara otomatis karena tipe data yang lebih besar mampu menampung nilai dari tipe data yang lebih kecil tanpa kehilangan informasi.

Contohnya, tipe data int dapat diubah menjadi double secara otomatis.
### Contoh Asli dari W3Schools
Java

int myInt = 9;
double myDouble = myInt; // Automatic casting: int to double

System.out.println(myInt);
System.out.println(myDouble);

Output :
9
9.0

variabel myInt memiliki tipe data int dengan nilai 9. Kemudian, nilai tersebut dimasukkan ke dalam variabel myDouble yang menggunakan tipe data double.
Java akan mengubah nilai tersebut secara otomatis dari 9 menjadi 9.0.
## example
### Contoh Tambahan 1. Mengubah Umur Menjadi Tipe Data Double
Java

int umur = 20;
double umurDesimal = umur;

System.out.println("Umur: " + umur);
System.out.println("Umur dalam double: " + umurDesimal);

Output :
Umur: 20
Umur dalam double: 20.0

Pada contoh ini, saya membuat variabel umur dengan tipe data int dan nilai 20. Kemudian, nilainya dimasukkan ke variabel umurDesimal yang menggunakan tipe data double. Java akan mengubahnya secara otomatis menjadi 20.0.
### Contoh Tambahan 2. Mengubah Harga Barang Menjadi Double
Java

int harga = 15000;
double hargaBarang = harga;

System.out.println("Harga awal: " + harga);
System.out.println("Harga setelah casting: " + hargaBarang);

Output : 
Harga awal: 15000
Harga setelah casting: 15000.0

Pada contoh ini, menggunakan harga barang sebesar 15000 dengan tipe data int. Selanjutnya, harga tersebut diubah menjadi tipe data double secara otomatis. Hasilnya menjadi 15000.0.
### NARROWING CASTING
Narrowing Casting adalah proses mengubah tipe data yang ukurannya lebih besar menjadi tipe data yang ukurannya lebih kecil.

Berbeda dengan Widening Casting, proses ini harus dilakukan secara manual dengan menuliskan tipe data tujuan di dalam tanda kurung () sebelum nilai atau variabel yang ingin diubah.

Hal ini diperlukan karena proses perubahan tipe data bisa menyebabkan sebagian informasi hilang. Contohnya, angka di belakang koma akan hilang ketika tipe data double diubah menjadi int.
### Contoh Asli dari W3Schools
Java

double myDouble = 9.78d;
int myInt = (int) myDouble; // Manual casting: double to int

System.out.println(myDouble);
System.out.println(myInt);

Output:
9.78
9

Pada contoh tersebut, variabel myDouble memiliki nilai 9.78 dengan tipe data double. Kemudian, nilainya diubah menjadi tipe data int menggunakan (int).

Karena tipe data int tidak menyimpan angka di belakang koma, nilai 9.78 berubah menjadi 9. Jadi, angka desimalnya dihilangkan, bukan dibulatkan.
### Contoh Tambahan 3. Mengubah Nilai Desimal Menjadi Bilangan Bulat
Java

double nilai = 87.9;
int nilaiBulat = (int) nilai;
System.out.println("Nilai awal: " + nilai);
System.out.println("Nilai setelah casting: " + nilaiBulat);

Output: 
Nilai awal: 87.9
Nilai setelah casting: 87

Pada contoh ini, saya membuat variabel nilai dengan tipe data double dan nilai 87.9. Kemudian, nilai tersebut diubah menjadi int menggunakan (int). Angka di belakang koma akan dihilangkan sehingga hasilnya menjadi 87.
### Contoh Tambahan 4. Mengubah Berat Badan Menjadi Bilangan Bulat
Java

double beratBadan = 52.8;
int berat = (int) beratBadan;

System.out.println("Berat badan awal: " + beratBadan);
System.out.println("Berat badan setelah casting: " + berat);

Output : 
Berat badan awal: 52.8
Berat badan setelah casting: 52

menggunakan variabel beratBadan dengan tipe data double yang bernilai 52.8. Setelah diubah menjadi tipe data int, angka desimalnya dihilangkan sehingga hasilnya menjadi 52.
### Real-Life Example (Contoh dalam Kehidupan Nyata)
Type Casting juga bisa digunakan dalam perhitungan sehari-hari. Salah satu contohnya adalah menghitung persentase nilai yang diperoleh seseorang dari total nilai maksimal.

Dalam perhitungan ini, Type Casting digunakan agar hasil pembagian berupa angka desimal (double), bukan hanya bilangan bulat (int).
### Contoh Asli dari W3Schools
Java

// Menentukan nilai maksimal dalam permainan
int maxScore = 500;

// Nilai yang diperoleh pemain
int userScore = 423;

// Menghitung persentase nilai pemain
double percentage = (double) userScore / maxScore * 100.0d;

System.out.println("User's percentage is " + percentage);

Output :
User's percentage is 84.6

nilai maksimal dalam permainan adalah 500, sedangkan nilai yang diperoleh pemain adalah 423.

Untuk menghitung persentasenya, variabel userScore diubah terlebih dahulu dari tipe data int menjadi double menggunakan (double).

Setelah itu, Java menghitung nilai persentase dengan membagi nilai pemain dengan nilai maksimal, kemudian mengalikannya dengan 100.

Hasil akhirnya adalah 84.6%.
## Attribute
Beberapa elemen penting dalam Java Type Casting:

Type Casting: Proses mengubah suatu tipe data menjadi tipe data lainnya.

Widening Casting: Konversi tipe data yang lebih kecil ke tipe data yang lebih besar secara otomatis.

Narrowing Casting: Konversi tipe data yang lebih besar ke tipe data yang lebih kecil secara manual.

Automatic Casting: Proses konversi yang dilakukan secara otomatis oleh Java.

Manual Casting: Proses konversi yang dilakukan dengan menuliskan tipe data tujuan di dalam tanda kurung.

(int): Contoh penulisan casting untuk mengubah nilai menjadi int.

(double): Contoh penulisan casting untuk mengubah nilai menjadi double.
### Contoh Tambahan 5. Menghitung Rata-Rata Nilai Siswa
Java

int nilai1 = 80;
int nilai2 = 85;
int nilai3 = 90;

double rataRata = (double) (nilai1 + nilai2 + nilai3) / 3;

System.out.println("Nilai 1: " + nilai1);
System.out.println("Nilai 2: " + nilai2);
System.out.println("Nilai 3: " + nilai3);
System.out.println("Rata-rata nilai: " + rataRata);

Output : 
Nilai 1: 80
Nilai 2: 85
Nilai 3: 90
Rata-rata nilai: 85.0

Pada contoh ini, saya menghitung rata-rata dari tiga nilai siswa. Semua nilai awalnya menggunakan tipe data int. Kemudian, hasil penjumlahan diubah menjadi double sebelum dibagi 3. Tujuannya agar hasil perhitungan dapat menampilkan angka desimal jika diperlukan.

## Security and Privacy

Dalam penggunaan Type Casting, ada beberapa hal yang perlu diperhatikan agar proses konversi tidak menyebabkan kesalahan atau perubahan nilai yang tidak diinginkan.

Kehilangan Data: Narrowing Casting dapat menghilangkan sebagian informasi, misalnya angka desimal ketika double diubah menjadi int.

Overflow: Konversi ke tipe data yang memiliki rentang nilai lebih kecil dapat menyebabkan hasil yang tidak sesuai jika nilai awal terlalu besar atau terlalu kecil.

Ketelitian Angka: Penggunaan tipe data float dapat mengurangi ketelitian angka dibandingkan double.

Pemeriksaan Nilai: Pastikan nilai yang akan dikonversi sesuai dengan rentang tipe data tujuan agar hasil program tetap akurat.

## Technical Summary

Java Type Casting merupakan proses konversi tipe data yang memiliki dua jenis utama:

Widening Casting: Mengubah tipe data yang lebih kecil menjadi tipe data yang lebih besar secara otomatis.

Narrowing Casting: Mengubah tipe data yang lebih besar menjadi tipe data yang lebih kecil secara manual menggunakan tanda kurung.

Widening Casting umumnya dapat dilakukan tanpa kehilangan informasi nilai. Sementara itu, Narrowing Casting berpotensi menyebabkan hilangnya sebagian informasi, seperti angka desimal.

## Spesifications
Beberapa ketentuan teknis dalam Java Type Casting:

Type Casting digunakan untuk mengubah tipe data menjadi tipe data lainnya.

Widening Casting dilakukan secara otomatis oleh Java.

Narrowing Casting dilakukan secara manual dengan menuliskan tipe data tujuan di dalam tanda kurung.

Penulisan tipe data tujuan menggunakan format seperti (int), (double), atau (float).

Konversi double menjadi int akan menghilangkan angka di belakang koma, bukan membulatkannya.

Setiap tipe data memiliki rentang nilai dan tingkat ketelitian yang berbeda.

## Compatibility

Java Type Casting merupakan fitur bawaan bahasa pemrograman Java sehingga dapat digunakan pada lingkungan yang mendukung Java.

Kompatibilitasnya meliputi:

Java Compiler: Mendukung proses kompilasi kode yang menggunakan Type Casting.

Java Runtime Environment (JRE): Mendukung eksekusi program Java yang menggunakan Type Casting.

Primitive Data Types: Dapat digunakan pada tipe data primitif seperti byte, short, char, int, long, float, dan double.

Java IDE: Dapat digunakan pada berbagai IDE Java, seperti NetBeans, IntelliJ IDEA, dan Eclipse.

Java Development Kit (JDK): Mendukung penulisan, kompilasi, dan pengembangan program Java yang menggunakan Type Casting.

## Reference
W3Schools - Java Type Casting

Oracle - Java Language Basics

Oracle - Primitive Data Types
