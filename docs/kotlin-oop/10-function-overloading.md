# Function Overloading

**Function overloading** adalah membuat beberapa function dengan nama yang sama di dalam satu class. Syaratnya, parameternya harus berbeda: jumlahnya, tipenya, atau urutan tipenya.

```kotlin
class Person(val name: String) {

    fun sayHello() {
        println("Halo, saya $name")
    }

    fun sayHello(other: String) {
        println("Halo $other, saya $name")
    }

    fun sayHello(other: String, times: Int) {
        repeat(times) { print("Halo ") }
        println("$other!")
    }
}

fun main() {
    val ujang = Person("Ujang Seblak")

    ujang.sayHello()
    ujang.sayHello("Tuti Galon")
    ujang.sayHello("Tuti Galon", 3)
}
```

Output:

```text
Halo, saya Ujang Seblak
Halo Tuti Galon, saya Ujang Seblak
Halo Halo Halo Tuti Galon!
```

Kotlin memilih function berdasarkan argument yang diberikan.

## Return Type Tidak Cukup

Dua function yang hanya berbeda return type tidak dapat dibedakan, sehingga menghasilkan error:

```kotlin
class Calculator {
    fun hitung(a: Int): Int = a * 2
    fun hitung(a: Int): String = "hasil $a" // error
}
```

!!! tip "Overloading atau default value?"
    Jika isi function-nya sama dan hanya sebagian parameter yang opsional, [default value](../kotlin-dasar/21-function-default-parameter.md) lebih ringkas.
