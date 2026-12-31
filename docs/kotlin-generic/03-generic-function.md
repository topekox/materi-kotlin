# Generic Function

Function juga bisa memiliki parameter tipe sendiri. Penulisannya **sebelum** nama function:

```kotlin
class Greeter(val name: String) {
    fun <T> sayHello(param: T) {
        println("Halo $param, saya $name")
    }
}

fun main() {
    val greeter = Greeter("Paijo")

    greeter.sayHello<String>("Tukiyem")
    greeter.sayHello(17) // tipe ditebak compiler
}
```

Output:

```text
Halo Tukiyem, saya Paijo
Halo 17, saya Paijo
```

`T` hanya dikenal di dalam function `sayHello`. Class `Greeter` sendiri tidak perlu menjadi generic.

## Sebagai Return Type

Generic function bisa berada di luar class, dan `T` bisa dipakai sebagai tipe hasil:

```kotlin
fun <T> pickFirst(items: List<T>): T = items.first()

fun main() {
    val name: String = pickFirst(listOf("Sutinah", "Mukidi"))
    val number: Int = pickFirst(listOf(7, 8, 9))

    println(name)
    println(number)
}
```

Output:

```text
Sutinah
7
```

Tanpa generic, kita harus menulis satu function untuk `String` dan satu lagi untuk `Int`.
