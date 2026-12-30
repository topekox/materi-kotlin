# Delegation

**Delegation** adalah meneruskan pekerjaan ke object lain. Ibarat bos yang menerima tugas, lalu menyerahkannya ke karyawan.

## Cara Manual

```kotlin
interface Greeter {
    fun sayHello(name: String)
    fun sayGoodbye(name: String)
}

class PoliteGreeter : Greeter {
    override fun sayHello(name: String) = println("Selamat datang, $name")
    override fun sayGoodbye(name: String) = println("Hati-hati di jalan, $name")
}

class Receptionist(private val greeter: Greeter) : Greeter {
    override fun sayHello(name: String) = greeter.sayHello(name)
    override fun sayGoodbye(name: String) = greeter.sayGoodbye(name)
}

fun main() {
    Receptionist(PoliteGreeter()).sayHello("Joko Sandal")
}
```

Output:

```text
Selamat datang, Joko Sandal
```

Setiap function harus diteruskan satu per satu. Jika ada 20 function, kodenya menjadi panjang.

## Menggunakan `by`

Kata kunci `by` membuat Kotlin meneruskan semuanya secara otomatis:

```kotlin
interface Greeter {
    fun sayHello(name: String)
    fun sayGoodbye(name: String)
}

class PoliteGreeter : Greeter {
    override fun sayHello(name: String) = println("Selamat datang, $name")
    override fun sayGoodbye(name: String) = println("Hati-hati di jalan, $name")
}

class Receptionist(greeter: Greeter) : Greeter by greeter

fun main() {
    val receptionist = Receptionist(PoliteGreeter())
    receptionist.sayHello("Joko Sandal")
    receptionist.sayGoodbye("Joko Sandal")
}
```

Output:

```text
Selamat datang, Joko Sandal
Hati-hati di jalan, Joko Sandal
```

```mermaid
sequenceDiagram
    participant M as main
    participant R as Receptionist
    participant P as PoliteGreeter
    M->>R: sayHello("Joko Sandal")
    R->>P: diteruskan otomatis
    P-->>M: Selamat datang, Joko Sandal
```

## Mengganti Sebagian Function

Function yang ditulis sendiri akan dipakai, dan sisanya tetap diteruskan:

```kotlin
interface Greeter {
    fun sayHello(name: String)
    fun sayGoodbye(name: String)
}

class PoliteGreeter : Greeter {
    override fun sayHello(name: String) = println("Selamat datang, $name")
    override fun sayGoodbye(name: String) = println("Hati-hati di jalan, $name")
}

class GrumpyReceptionist(greeter: Greeter) : Greeter by greeter {
    override fun sayHello(name: String) = println("Hmm, $name lagi")
}

fun main() {
    val receptionist = GrumpyReceptionist(PoliteGreeter())
    receptionist.sayHello("Joko Sandal")
    receptionist.sayGoodbye("Joko Sandal")
}
```

Output:

```text
Hmm, Joko Sandal lagi
Hati-hati di jalan, Joko Sandal
```

!!! info "Hanya untuk interface"
    Delegation class dengan `by` hanya berlaku untuk interface, tidak untuk class.
