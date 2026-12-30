# Companion Object

**Companion object** adalah object di dalam class yang isinya bisa diakses langsung lewat nama class. Konsep ini mirip `static` di Java.

```kotlin
class Warung(val name: String) {
    companion object {
        const val MAX_DEBT: Int = 50_000

        fun slogan(): String = "Boleh utang, asal ingat"
    }
}

fun main() {
    println(Warung.MAX_DEBT)
    println(Warung.slogan())
    println(Warung.Companion.slogan())
}
```

Output:

```text
50000
Boleh utang, asal ingat
Boleh utang, asal ingat
```

Nama bawaannya adalah `Companion`, dan biasanya tidak perlu ditulis. Satu class hanya boleh memiliki satu companion object.

## Factory Function

Companion object sering dipakai untuk menyediakan cara membuat object:

```kotlin
class Customer private constructor(val name: String, val code: String) {
    companion object {
        private var counter = 0

        fun register(name: String): Customer {
            counter++
            return Customer(name, "CUST-$counter")
        }
    }
}

fun main() {
    val customer1 = Customer.register("Tuti Galon")
    val customer2 = Customer.register("Ujang Seblak")

    println("${customer1.code} ${customer1.name}")
    println("${customer2.code} ${customer2.name}")
}
```

Output:

```text
CUST-1 Tuti Galon
CUST-2 Ujang Seblak
```

Companion object bisa memanggil constructor `private` karena berada di dalam class yang sama. `counter` dimiliki bersama, bukan oleh setiap object `Customer`.
