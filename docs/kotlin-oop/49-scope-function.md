# Scope Function

**Scope function** menjalankan blok kode terhadap sebuah object. Kotlin menyediakan lima: `let`, `run`, `with`, `apply`, dan `also`.

Perbedaannya hanya dua: cara menyebut object di dalam blok, dan nilai yang dikembalikan.

| Function | Object disebut | Mengembalikan |
|---|---|---|
| `let` | `it` | Hasil lambda |
| `run` | `this` | Hasil lambda |
| `with` | `this` | Hasil lambda |
| `apply` | `this` | Object itu sendiri |
| `also` | `it` | Object itu sendiri |

## `let`

Mengubah object menjadi nilai lain, atau menjalankan kode hanya jika tidak `null`:

```kotlin
class Student(val name: String, val age: Int)

fun main() {
    val student: Student? = Student("Udin Cemilan", 15)

    val text = student?.let {
        "${it.name} berumur ${it.age} tahun"
    }
    println(text)
}
```

Output:

```text
Udin Cemilan berumur 15 tahun
```

## `run`

Sama seperti `let`, tetapi memakai `this` yang boleh tidak ditulis:

```kotlin
class Student(val name: String, val age: Int)

fun main() {
    val text = Student("Udin Cemilan", 15).run {
        "$name berumur $age tahun"
    }
    println(text)
}
```

Output:

```text
Udin Cemilan berumur 15 tahun
```

## `with`

Sama seperti `run`, tetapi object-nya ditulis sebagai argument:

```kotlin
class Student(val name: String, val age: Int)

fun main() {
    val student = Student("Udin Cemilan", 15)

    with(student) {
        println(name)
        println(age)
    }
}
```

Output:

```text
Udin Cemilan
15
```

## `apply`

Mengatur isi object, lalu mengembalikan object tersebut:

```kotlin
class Order {
    var customer: String = ""
    var food: String = ""
    var spicy: Boolean = false
}

fun main() {
    val order = Order().apply {
        customer = "Ujang Seblak"
        food = "Seblak Ceker"
        spicy = true
    }
    println("${order.customer}: ${order.food}, pedas=${order.spicy}")
}
```

Output:

```text
Ujang Seblak: Seblak Ceker, pedas=true
```

## `also`

Melakukan hal tambahan, seperti mencatat log, tanpa mengubah alur:

```kotlin
fun main() {
    val foods = mutableListOf("Cilok", "Seblak")
        .also { println("Awal: $it") }

    foods.add("Batagor")
    println("Akhir: $foods")
}
```

Output:

```text
Awal: [Cilok, Seblak]
Akhir: [Cilok, Seblak, Batagor]
```

## Memilih Scope Function

```mermaid
flowchart TD
    A{Butuh hasil apa?} -->|Object itu sendiri| B{Untuk apa?}
    A -->|Nilai lain| C{Object bisa null?}
    B -->|Mengatur isinya| D[apply]
    B -->|Hal tambahan, misalnya log| E[also]
    C -->|Ya| F["?.let"]
    C -->|Tidak| G[run atau with]
```

!!! tip "Jangan bertumpuk"
    Scope function di dalam scope function membuat `it` dan `this` membingungkan. Pakai variable biasa jika mulai sulit dibaca.
