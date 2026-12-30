# Object

Object dibuat dengan memanggil nama class seperti memanggil function. Kotlin tidak memakai kata kunci `new` seperti Java.

```kotlin
class Person

fun main() {
    val bambang = Person()
    val siti: Person = Person()

    println(bambang === siti)
}
```

Output:

```text
false
```

Hasilnya `false` karena `bambang` dan `siti` adalah dua object yang berbeda, walaupun dibuat dari class yang sama.

## Variable Menyimpan Referensi

Variable tidak berisi object-nya langsung, melainkan referensi yang menunjuk ke object tersebut. Jika sebuah variable diisi dengan variable lain, keduanya menunjuk object yang sama:

```kotlin
class Person

fun main() {
    val bambang = Person()
    val gorengan = bambang

    println(bambang === gorengan)
}
```

Output:

```text
true
```

```mermaid
flowchart LR
    A[bambang] --> O1["object Person 1"]
    B[gorengan] --> O1
    C[siti] --> O2["object Person 2"]
```
