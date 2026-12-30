# Exception dalam OOP

Dasar `try`, `catch`, dan `finally` sudah dibahas di [Exception](../kotlin-dasar/44-exception.md). Dalam OOP, exception juga sebuah class, sehingga kita bisa membuatnya sendiri.

```mermaid
classDiagram
    Throwable <|-- Error
    Throwable <|-- Exception
    Exception <|-- RuntimeException
    RuntimeException <|-- IllegalArgumentException
    RuntimeException <|-- NullPointerException
    Exception <|-- ValidationException
```

`Error` adalah masalah berat seperti kehabisan memory, dan umumnya tidak ditangkap. `ValidationException` adalah contoh buatan kita sendiri.

## Membuat Exception Sendiri

```kotlin
class ValidationException(message: String) : Exception(message)

fun sayHello(name: String) {
    if (name.isBlank()) {
        throw ValidationException("Nama masih kosong")
    }
    println("Halo $name")
}

fun main() {
    try {
        sayHello("Ujang Seblak")
        sayHello("")
        println("Baris ini tidak dijalankan")
    } catch (e: ValidationException) {
        println("Validasi gagal: ${e.message}")
    } finally {
        println("Selesai")
    }
}
```

Output:

```text
Halo Ujang Seblak
Validasi gagal: Nama masih kosong
Selesai
```

Dengan class sendiri, kesalahan validasi dapat dibedakan dari kesalahan lain.

## Exception dengan Data Tambahan

```kotlin
class NotEnoughBalanceException(val shortage: Int) :
    Exception("Saldo kurang $shortage")

fun pay(balance: Int, price: Int) {
    if (price > balance) throw NotEnoughBalanceException(price - balance)
    println("Lunas")
}

fun main() {
    try {
        pay(balance = 10_000, price = 12_000)
    } catch (e: NotEnoughBalanceException) {
        println(e.message)
        println("Pinjam teman sebesar ${e.shortage}")
    }
}
```

Output:

```text
Saldo kurang 2000
Pinjam teman sebesar 2000
```

## Urutan `catch`

`catch` dicek dari atas ke bawah. Tulis yang paling spesifik lebih dulu, lalu yang umum:

```kotlin
open class OrderException(message: String) : Exception(message)
class OutOfStockException(food: String) : OrderException("$food habis")

fun main() {
    try {
        throw OutOfStockException("Kerupuk")
    } catch (e: OutOfStockException) {
        println("Stok: ${e.message}")
    } catch (e: OrderException) {
        println("Pesanan: ${e.message}")
    }
}
```

Output:

```text
Stok: Kerupuk habis
```

Jika urutannya dibalik, blok `OutOfStockException` tidak pernah dijalankan karena sudah ditangkap oleh parent-nya.
