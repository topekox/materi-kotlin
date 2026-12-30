# Anonymous Class

Kadang kita membutuhkan object dari sebuah interface hanya untuk satu kali pakai. Daripada membuat class baru, gunakan **anonymous class** dengan kata kunci `object`:

```kotlin
interface Action {
    fun run()
}

fun fire(action: Action) {
    println("Mulai")
    action.run()
}

fun main() {
    fire(object : Action {
        override fun run() {
            println("Menggoreng tahu")
        }
    })

    fire(object : Action {
        override fun run() {
            println("Tahu gosong")
        }
    })
}
```

Output:

```text
Mulai
Menggoreng tahu
Mulai
Tahu gosong
```

Kedua object di atas dibuat dari class tanpa nama yang ditulis langsung di tempat pemakaiannya.

## Mengakses Variable di Sekitarnya

```kotlin
interface Counter {
    fun next(): Int
}

fun main() {
    var total = 0

    val counter = object : Counter {
        override fun next(): Int {
            total++
            return total
        }
    }

    counter.next()
    counter.next()
    println(total)
}
```

Output:

```text
2
```

## Dari Abstract Class

Anonymous class juga bisa dibuat dari class. Bedanya, constructor-nya harus dipanggil dengan `()`:

```kotlin
abstract class Animal(val name: String) {
    abstract fun sound(): String
}

fun main() {
    val animal = object : Animal("Kucing Oren") {
        override fun sound(): String = "meong minta makan"
    }

    println("${animal.name}: ${animal.sound()}")
}
```

Output:

```text
Kucing Oren: meong minta makan
```

## Lebih Singkat dengan `fun interface`

Interface yang hanya memiliki satu function abstract dapat ditandai `fun interface`, sehingga bisa diisi langsung dengan lambda:

```kotlin
fun interface Action {
    fun run()
}

fun fire(action: Action) = action.run()

fun main() {
    fire { println("Menggoreng tahu") }
}
```

Output:

```text
Menggoreng tahu
```
