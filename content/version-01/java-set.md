---
date: 2026-12-28 23:30:00 +0700
title: Java Set
group: JAVA
sorts: 32
terms: Programming
owner: Tazkiya Laila Ramadhani
description: Penjelasan Java Set
---

## General
Set adalah koleksi yang tidak menerima data ganda. Set itu interface, jadi dibuat lewat class seperti Hashset.

## Attribute
- add(): menambah data
- contains(): mengecek data
- remove(): menghapus data
- size(): jumlah data
  
## Example
### Code Snippet 1
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    Set<String> s = new HashSet<>();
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
    Set<String> s = new HashSet<>();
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
    Set<String> s = new HashSet<>();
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
    Set<String> s = new HashSet<>();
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
    Set<String> s = new HashSet<>();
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
O(1) rata-rata pada HashSet.

## Specifications
- Package: java.util
- Jenis: Interface
- Implementasi: HashSet, TreeSet, LinkedHashSet

## Compatibility
| Teknologi | Status |
| --- | --- |
| Java SE 7+ | Didukung |
| Android | Didukung |

## Reference
W3Schools. (n.d.). *Java Set*. https://www.w3schools.com/java/java_set.asp
