# super Keyword

Setelah function atau properties di-override, versi milik parent masih dapat diakses dari dalam child dengan kata kunci `super`.

```kotlin
open class Shape {
    open val corner: Int = 0

    open fun printName() {
        println("Ini adalah Shape")
    }
}

class Rectangle : Shape() {
    override val corner: Int = 4
    val parentCorner: Int = super.corner

    override fun printName() {
        super.printName()
        println("Lebih tepatnya Rectangle")
    }
}

fun main() {
    val rectangle = Rectangle()

    println(rectangle.corner)
    println(rectangle.parentCorner)
    rectangle.printName()
}
```

Output:

```text
4
0
Ini adalah Shape
Lebih tepatnya Rectangle
```

`super.printName()` membuat child dapat **menambahkan** perilaku tanpa menyalin ulang kode milik parent.

## `this` dan `super`

| Kata kunci | Menunjuk ke |
|---|---|
| `this` | Object saat ini |
| `super` | Versi milik parent dari object saat ini |
