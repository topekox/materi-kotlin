# Generic Extension Function

[Extension function](../kotlin-oop/28-extension-function.md) bisa ditujukan untuk tipe generic tertentu saja:

```kotlin
class Box<T>(val content: T)

fun Box<String>.shout() = println(content.uppercase())

fun Box<Int>.double() = println(content * 2)

fun main() {
    val text = Box("cilok")
    val number = Box(21)

    text.shout()
    number.double()
    // number.shout() // error: hanya untuk Box<String>
}
```

Output:

```text
CILOK
42
```

## Untuk Semua Tipe

Deklarasikan parameter tipe pada extension function agar berlaku untuk semua `Box`:

```kotlin
class Box<T>(val content: T)

fun <T> Box<T>.describe() = println("Kotak berisi $content")

fun main() {
    Box("Bejo").describe()
    Box(3.5).describe()
}
```

Output:

```text
Kotak berisi Bejo
Kotak berisi 3.5
```

## Dengan Constraint

```kotlin
fun <T : Comparable<T>> List<T>.largest(): T {
    var result = first()
    for (item in this) {
        if (item > result) result = item
    }
    return result
}

fun main() {
    println(listOf(3, 9, 4).largest())
    println(listOf("Mukidi", "Tumini", "Bejo").largest())
}
```

Output:

```text
9
Tumini
```

`String` dibandingkan berdasarkan urutan abjad.
