# super Constructor

Child wajib memanggil constructor parent. Ada dua cara, tergantung apakah child memiliki primary constructor.

## Melalui Primary Constructor

```kotlin
open class Customer(val name: String, val type: String, val balance: Long)

class PremiumCustomer(name: String, balance: Long) : Customer(name, "Premium", balance)

fun main() {
    val customer = PremiumCustomer("Tuti Galon", 5_000_000)
    println("${customer.name}, ${customer.type}, ${customer.balance}")
}
```

Output:

```text
Tuti Galon, Premium, 5000000
```

## Melalui `super(...)`

Jika child hanya memiliki secondary constructor, panggil constructor parent dengan `super(...)`:

```kotlin
open class Customer(val name: String, val type: String, val balance: Long)

class SultanCustomer : Customer {
    constructor(name: String) : super(name, "Sultan", 0)
    constructor(name: String, balance: Long) : super(name, "Sultan", balance)
}

fun main() {
    val customer1 = SultanCustomer("Juragan Cendol")
    val customer2 = SultanCustomer("Ratu Diskon", 1_000_000_000)

    println("${customer1.name}, ${customer1.type}, ${customer1.balance}")
    println("${customer2.name}, ${customer2.type}, ${customer2.balance}")
}
```

Output:

```text
Juragan Cendol, Sultan, 0
Ratu Diskon, Sultan, 1000000000
```

Perhatikan bahwa `: Customer` pada `SultanCustomer` ditulis tanpa tanda kurung, karena pemanggilannya dilakukan oleh setiap secondary constructor.

## Urutan Pembuatan Object

Bagian parent selalu dibuat lebih dulu:

```kotlin
open class Customer(val name: String) {
    init { println("1. Customer $name dibuat") }
}

class PremiumCustomer(name: String) : Customer(name) {
    init { println("2. PremiumCustomer $name dibuat") }
}

fun main() {
    PremiumCustomer("Tuti Galon")
}
```

Output:

```text
1. Customer Tuti Galon dibuat
2. PremiumCustomer Tuti Galon dibuat
```
