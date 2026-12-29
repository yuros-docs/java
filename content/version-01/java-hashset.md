---
date: 2026-12-28T23:45:00 +0700
title: Java HashSet
group: JAVA
sorts: 32
terms: Programming
owner: Tazkiya Laila Ramadhani
description: Penjelasan Java HashSet
---

## General
HashSet menyimpan data unik dan urutannya tidak dijamin
## Attribute[
- add(): menambah data
- contains(): mengecek data
- remove(): menghapis data
- size(): jumlah data
  
## Example
### Code Snippet 1
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    HashSet<String> s = new HashSet<>();
    s.add("B");
    s.add("A");
    System.out.println(s);
  }
}
```

### Code Snippet 2
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    HashSet<String> s = new HashSet<>();
    s.add("B");
    s.add("A");
    s.add("A");
    System.out.println(s.size()); // 2
  }
}
```

### Code Snippet 3
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    HashSet<String> s = new HashSet<>();
    s.add("B");
    s.add("A");
    System.out.println(s.contains("A")); // true
  }
}
```

### Code Snippet 4
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    HashSet<String> s = new HashSet<>();
    s.add("B");
    s.add("A");
    s.remove("A");
    System.out.println(s);
  }
}
```

### Code Snippet 5
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    HashSet<String> s = new HashSet<>();
    s.add("B");
    s.add("A");
    for (String x : s) {
      System.out.println(x);
    }
  }
}
```

## Security and Privacy
Tidak thread-safe, dan data sensitif tetap harus dilindungi.

## Technical Summary
Tambah dan cari rata-rata O(1)

## Spesifications
- Package: java.util
- Jenis: Class
- Implements: Set

## Compability
| Teknologi | Status |
| --- | --- |
| Java SE 7+ | Didukung |
| Android | Didukung |

## Reference
W3Schools. (n.d.). *Java HashSet* https://www.w3schools.com/java/java_hashset.asp
