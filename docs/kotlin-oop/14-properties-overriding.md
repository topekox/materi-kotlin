# Properties Overriding

Selain function, properties milik parent juga dapat ditulis ulang di child. Aturannya sama: `open` di parent dan `override` di child.

```kotlin
open class Shape {
    open val corner: Int = 0
}

class Rectangle : Shape() {
    override val corner: Int = 4
}

class Triangle : Shape() {
    override val corner: Int = 3
}

fun main() {
    println(Shape().corner)
    println(Rectangle().corner)
    println(Triangle().corner)
}
```

Output:

```text
0
4
3
```

## Override di Constructor

```kotlin
open class Snack {
    open val taste: String = "tawar"
}

class Seblak(override val taste: String) : Snack()

fun main() {
    println(Snack().taste)
    println(Seblak("pedas level 5").taste)
}
```

Output:

```text
tawar
pedas level 5
```

## `val` Menjadi `var`

Properties `val` boleh di-override menjadi `var`, karena child hanya menambahkan kemampuan mengubah. Sebaliknya, `var` tidak boleh di-override menjadi `val`.

!!! warning "Hindari memakai properties `open` di `init` parent"
    Constructor parent dijalankan sebelum properties child diisi. Jika `init` di parent membaca properties yang di-override, nilainya masih kosong: `0`, `false`, atau `null`.
