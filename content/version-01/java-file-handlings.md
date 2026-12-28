# JAVA FILES HANDLING 

| Properti | Nilai |
| :--- | :--- |
| date | 2026-12-27 |
| title | Java files handling |
| group | 3C |
| sorts | 5 |
| terms | "programing" |
| owner | Sabrina Aulia Hafazah |
| description | Penjelasan java files handling (membuat, menulis, membaca, mendapatkan informasi, dan menghapus file)|

## General

Java menyedikan fitur untuk mengelola file melalui package java.io. Salah satu class yang digunakan adalah File. Class ini untuk kita menentukan file/direktori yang ingin dikelola, memeriksa keberadaanya, melihat informasi file serta melakukan operasi seperti membuat dan menghapus file. Untuk mengelola class File, kita perlu mengimpor java.io.File, kemudian membuat objek dengan menentukan nama atau lokasi file yang ingin digunakan. 

contoh: 

            import java.io.File;  // Import the File class

            File myObj = new File("filename.txt"); // Specify the filename
            
Pada contoh 'myObj' digunakan untuk mewakili file bernama 'filename.txt. Pembuatan ini belum berarti file sudah dibuat, untuk membuat file diperlukan 'createNewFile()


## Attribute

Class file mempunyai beberapa metode yanng dapat digunakan untuk mengelola dan mendapatkan informasi file yaitu : 

| Metode | Tipe | Deskripsi |
| :--- | :---: | ---: |
| canRead() | Boolean | memeriksa apakah file dapat dibaca |
| canWrite() | boolean | memeriksa apakah file bisa ditulis | 
|createNewFile() | boolean | memebuat file kosong |
|delete() | boolean | menghapus file |
|exists() | boolean | memeriksa apakah file tersedia |
|getName() | string | mengembalikan file |
|getAbsolutePath() string | mengembalikan lokasi atau alamat lengkap file |
|length() | long | mengembalikan ukuran file dalam byte | 
|list() | string | mengembalikan daftar file dalam direktori |
|mkdir() | boolean | membuat direktori atau folder |

## Example

5 contoh java handling file 

###  code snipet 1 -- membuat file 

Pada java, bisa membuat file baru memakai metode createNewFile() dari class file 

 import java.io.File;

      import java.io.IOException;

      public class CreateFile { 

        public static void main(String[] args) {

          try {

            File myObj + new File("filename.txt"); 

            if (myObj.createNewFile()) {

              System.out.printIn("File craeted: " + myObj.getName());

            } else {

              System.out.printIN("File already exists.")'

            }

          } catch (IOExpection e) {

            System.out.printIn("An error occurred.");

            e.printStackTrace(); 

          }

        }

      }

  
outputnya akan jadi "file created: filename.txt"

###  code snipet 2 -- menulis file 

untuk pemula caara paling mudah untuk menulis teks ke dalam file adalah menggunakan class FileWriter. Pada contoh dibawah ini menggunakan FileWriter dengan cara write() untuk membuat dan menuliskan teks ke dalam file. Setelah selesai menulis, tutup menggunakan cara close(). Bisa juga menulis file menggunakan try-with-resources. Fitur ini memastikan writer ditutup secara otomatis, bahkan ketika terjadi keselahan. 

contoh : 

      import java.io.File;

      import java.io.IOException;

      public class WriteToFile { 

        public static void main(String[] args) {

          try {

            FileWriter myWriter = new FileWriter("filename.txt"); 

            myWriter.write("Files in Java might be tricky, but it is fun enough!");

            myWriter.close(); 

            System.out.printIn("Successfully wrote to the file.");
            
            } catch (IOException e) {

              System.out.printIN("An error occurred.");

              e.printStackTrace();

           }

      }

  }

  
outputnya akan menjadi "Successfully wrote to the file."

###  code snipet 3 -- membaca file 

untuk membaca isi file teks, bisa menggunakan calss Scanner. Pada contoh berikut, class Scanner dipakai untuk mmebaca isi files yang telah dibuat sebelumnya. 

Contoh : 

      import java.io.File;                  // Import the File class
      import java.io.FileNotFoundException; // Import this class to handle errors
      import java.util.Scanner;             // Import the Scanner class to read text files

      public class ReadFile {
      
        public static void main(String[] args) {
        
          File myObj = new File("filename.txt");

          // try-with-resources: Scanner will be closed automatically
          
          try (Scanner myReader = new Scanner(myObj)) {
      
              while (myReader.hasNextLine()) {
        
              String data = myReader.nextLine();
       
              System.out.println(data);
     
            }
    
          } catch (FileNotFoundException e) {
     
            System.out.println("An error occurred.");
     
            e.printStackTrace();
   
      }
 
    }

  }


Outputnya : "files in java might be tricky, but it is fun enough!"


###  code snipet 4 -- mendapatkan informasii file

untuk mendapatkan informasi lebih lanjut mengenai sebuah file, bisa menggunakan beberapa cara dari class file 

contoh : 

    import java.io.File;  // Import the File class

    public class GetFileInfo { 
  
        public static void main(String[] args) {
   
          File myObj = new File("filename.txt");
   
          if (myObj.exists()) {
      
            System.out.println("File name: " + myObj.getName());
      
            System.out.println("Absolute path: " + myObj.getAbsolutePath());
      
            System.out.println("Writeable: " + myObj.canWrite());
      
            System.out.println("Readable " + myObj.canRead());
     
            System.out.println("File size in bytes " + myObj.length());
   
          } else {
       
            System.out.println("The file does not exist.");
   
      }
  
    }

  }


outputnya : 
File name: filename.txt

Absolute path: C:\Users\MyName\filename.txt

Writeable: true

Readable: true

File size in bytes: 0


###  code snipet 5 -- menghapus file 

untuk menghapus file dalam Java, bisa menggunakan metode delete()

contoh : 

      import java.io.File;  // Import the File class

      public class DeleteFile {
  
        public static void main(String[] args) { 
    
        File myObj = new File("filename.txt"); 
   
        if (myObj.delete()) { 
     
        System.out.println("Deleted the file: " + myObj.getName());
   
      } else {
     
      System.out.println("Failed to delete the file.");
   
    } 
  
  } 

}


outputnya : Deleted the file: filename.txt


## Security and Privacy

-hak akses file, gunakan cara 'canRead() dan canWrite() untuk memeriksa izin membaca dan menulis file

-perlindungan data, jangan menyimpan informasi pribadi atau data penting dalam file yang dapat diakses secara bebas 

-keamanan penghapusan, pastikan nama dan lokasi file sudah benar sebelum menggunakan delete() karena file yang terhapus tidak bisa dikembalikan 


## Technical Summary

Java files menggunakan beberapa class dan cara yang mempunyai fungsi berbeda dalam proses pengelolaan file 

-java.io.file - untuk menentukan dan mengelola informasi file/direktori

-FileWriter - untuk menulis teks ke dalam file 

-Scanner - untuk membaca isi file 

-createNewFile() - untuk membuat file baru 

-write() - untuk menulis teks ke dalam file 

-close() - untuk menutup writer setelah digunakan 

-delete() - untuk menghapus file 


## Spesifications

-Bahasa pemrogramaan - Java 

- Package utama - java.io

- Class pengelolaan file - File

- Class penulisan file - FileWriter

- Class pembacaan file - Scanner

- format file (pada contoh) - .txt

- fitur try-with-resources - tersedia sejak java 7

## Compability

Java files bisa digunakan bersama berbagai sistem operasi dan teknologi pengembangan Java. Penggunaan path file perlu disesuaikan dengan sistem operasi yang digunakan. Di windows, tanda garis miring terbalik (\) ditulis dua kali (\\) agar bisa digunakan sebagai karakter path, untuk mac dan linux bisa ditulis seperti berikut : File myObj = new File("/Users/name/filename.txt");

## Reference

list of reference for documentation compilation, Use APA Style of citation

- W3Schools. (n.d.). Java files. https://www.w3schools.com/java/java_files.asp

- W3Schools. (n.d.). Java create files. https://www.w3schools.com/java/java_files_create.asp

- W3Schools. (n.d.). Java write to files. https://www.w3schools.com/java/java_files_write.asp

- W3Schools. (n.d.). Java read files. https://www.w3schools.com/java/java_files_read.asp

- W3Schools. (n.d.). Java delete files. https://www.w3schools.com/java/java_files_delete.asp

