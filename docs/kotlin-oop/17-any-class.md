# Any Class

Class yang dibuat tanpa parent otomatis menjadi child dari `Any`. Dengan kata lain, `Any` adalah induk semua class di Kotlin.

```mermaid
classDiagram
    class Any {
        +equals(other) Boolean
        +hashCode() Int
        +toString() String
    }
    Any <|-- String
    Any <|-- Int
    Any <|-- Laptop
    Any <|-- Phone
    Phone <|-- SmartPhone
```

Karena itu, setiap object memiliki tiga function berikut:

| Function | Kegunaan | Dibahas di |
|---|---|---|
| `toString()` | Bentuk teks dari object | [toString()](19-tostring.md) |
| `equals()` | Membandingkan dua object | [equals()](20-equals.md) |
| `hashCode()` | Bentuk angka dari object | [hashCode()](21-hashcode.md) |

## `Any` sebagai Tipe Data

Variable atau parameter bertipe `Any` dapat menerima data apa pun selain `null`:

```kotlin
class Laptop(val name: String)

fun main() {
    val items: List<Any> = listOf("Cilok", 10, true, 'A')

    for (item in items) {
        println(item)
    }

    println(Laptop("Laptop Kentang") is Any)
}
```

Output:

```text
Cilok
10
true
A
true
```

Untuk menerima `null` juga, gunakan `Any?`.

!!! warning "Jangan terlalu sering memakai `Any`"
    Dengan `Any`, compiler tidak lagi tahu data apa yang disimpan. Gunakan tipe yang spesifik selama memungkinkan.
