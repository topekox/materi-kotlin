# Class

Class dibuat dengan kata kunci `class`, diikuti nama class.

```kotlin
class Person
```

Jika class memiliki isi, tulis di dalam `{ }`:

```kotlin
class Person {
    // properties dan function
}
```

## Aturan Penamaan

- Nama class menggunakan `PascalCase`, misalnya `Person` atau `BankAccount`.
- Gunakan kata benda, karena class mewakili sebuah benda atau konsep.

## Class dan Nama File

Berbeda dengan Java, nama file di Kotlin tidak harus sama dengan nama class, dan satu file boleh berisi beberapa class. Meski begitu, biasakan menyimpan class `Person` di file `Person.kt` agar mudah dicari.

```kotlin
class Person

class Car

fun main() {
    println("Ada dua class di file ini")
}
```

Output:

```text
Ada dua class di file ini
```

Class di atas baru cetakan. Pada sub bab berikutnya kita membuat object darinya.
