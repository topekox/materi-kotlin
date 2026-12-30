# Destructuring Declaration

**Destructuring** memecah isi sebuah object ke beberapa variable sekaligus.

```kotlin
data class Game(val name: String, val price: Int)

fun main() {
    val game = Game("Balap Bajaj", 75_000)
    val (name, price) = game

    println(name)
    println(price)
}
```

Output:

```text
Balap Bajaj
75000
```

!!! warning "Berdasarkan urutan, bukan nama"
    `val (price, name) = game` membuat `price` berisi nama game. Yang menentukan adalah urutan properties di constructor.

## Function `componentN()`

Destructuring memanggil `component1()`, `component2()`, dan seterusnya. Data class membuatnya otomatis. Untuk class biasa, kita bisa menulisnya sendiri dengan kata kunci `operator`:

```kotlin
class Point(val x: Int, val y: Int) {
    operator fun component1(): Int = x
    operator fun component2(): Int = y
}

fun main() {
    val (x, y) = Point(3, 7)
    println("x=$x, y=$y")
}
```

Output:

```text
x=3, y=7
```

## Mengembalikan Beberapa Nilai

Function hanya bisa mengembalikan satu nilai. Dengan data class dan destructuring, hasilnya terasa seperti beberapa nilai:

```kotlin
data class MinMax(val min: Int, val max: Int)

fun minMax(a: Int, b: Int): MinMax =
    if (a < b) MinMax(a, b) else MinMax(b, a)

fun main() {
    val (min, max) = minMax(100, 10)
    println("min=$min, max=$max")
}
```

Output:

```text
min=10, max=100
```

## Mengabaikan Nilai dengan `_`

```kotlin
data class Student(val name: String, val age: Int, val score: Int)

fun main() {
    val (name, _, score) = Student("Udin Cemilan", 15, 88)
    println("$name: $score")
}
```

Output:

```text
Udin Cemilan: 88
```

## Pada Lambda dan Perulangan

```kotlin
data class Login(val username: String, val password: String)

fun check(login: Login, rule: (Login) -> Boolean): Boolean = rule(login)

fun main() {
    val valid = check(Login("cak.wifi", "sinyalkuat")) { (username, password) ->
        username == "cak.wifi" && password.length >= 8
    }
    println(valid)

    val prices = mapOf("Cilok" to 5_000, "Seblak" to 12_000)
    for ((food, price) in prices) {
        println("$food: $price")
    }
}
```

Output:

```text
true
Cilok: 5000
Seblak: 12000
```

Perhatikan tanda kurung pada `(username, password) ->`. Tanpa kurung, Kotlin menganggapnya dua parameter lambda.
