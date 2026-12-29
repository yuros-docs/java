---
date: 2026-12-28 23:59:00 +0700
title: Java TreeSet
group: JAVA
sorts: 32
terms: programming
owner: Tazkiya Laila Ramadhani
description: Penjelasan Java TreeSet
---

## General
TreeSet menyimpan data unik yang otomatis terurut.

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
    TreeSet<String> s = new TreeSet<>();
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
    TreeSet<String> s = new TreeSet<>();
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
    TreeSet<String> s = new TreeSet<>();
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
    TreeSet<String> s = new TreeSet<>();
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
    TreeSet<String> s = new TreeSet<>();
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
Tambah dan cari O(log n).

## Specifications
- Package: java.util
- Jenis: Class
- Implements: Set

## Compatibility
| Teknologi | Status |
| --- | --- |
| Java SE 7+ | Didukung |
| Android | Didukung |

## Reference
W3Schools. (n.d.). *Java TreeSet*. https://www.w3schools.com/java/java_treeset.asp
