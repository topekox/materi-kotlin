# Sealed Class

**Sealed class** adalah parent yang daftar child-nya terbatas. Semua child langsungnya harus berada di package dan module yang sama, sehingga compiler tahu persis apa saja child-nya.

Sealed class otomatis bersifat abstract, jadi tidak bisa dibuat menjadi object.

```kotlin
sealed class Operation

class Plus : Operation()
class Minus : Operation()
class Times : Operation()

fun calculate(a: Int, b: Int, operation: Operation): Int = when (operation) {
    is Plus -> a + b
    is Minus -> a - b
    is Times -> a * b
}

fun main() {
    println(calculate(10, 5, Plus()))
    println(calculate(10, 5, Minus()))
    println(calculate(10, 5, Times()))
}
```

Output:

```text
15
5
50
```

`when` di atas tidak membutuhkan `else`, karena semua child sudah ditangani.

## Compiler Mengingatkan Jika Ada yang Terlewat

```kotlin
sealed class Operation

class Plus : Operation()
class Minus : Operation()

fun calculate(a: Int, b: Int, operation: Operation): Int = when (operation) {
    is Plus -> a + b // error: Minus belum ditangani
}
```

!!! warning "Hindari `else` untuk sealed class"
    Jika `else` ditulis, compiler tidak lagi mengingatkan ketika ada child baru yang belum ditangani.

## Contoh: Hasil Sebuah Proses

Sealed class sangat cocok untuk hasil yang punya beberapa kemungkinan, masing-masing dengan data berbeda:

```mermaid
classDiagram
    class OrderResult {
        <<sealed>>
    }
    class Success {
        +String receipt
    }
    class Failed {
        +String reason
    }
    OrderResult <|-- Success
    OrderResult <|-- Failed
    OrderResult <|-- Waiting
```

```kotlin
sealed class OrderResult {
    data class Success(val receipt: String) : OrderResult()
    data class Failed(val reason: String) : OrderResult()
    data object Waiting : OrderResult()
}

fun message(result: OrderResult): String = when (result) {
    is OrderResult.Success -> "Berhasil, struk ${result.receipt}"
    is OrderResult.Failed -> "Gagal: ${result.reason}"
    OrderResult.Waiting -> "Abangnya masih ngulek"
}

fun main() {
    println(message(OrderResult.Waiting))
    println(message(OrderResult.Success("SEBLAK-001")))
    println(message(OrderResult.Failed("kerupuk habis")))
}
```

Output:

```text
Abangnya masih ngulek
Berhasil, struk SEBLAK-001
Gagal: kerupuk habis
```

`data object` adalah object tunggal dengan `toString()` yang rapi. Object tunggal dibahas di [Singleton Object](35-singleton-object.md). Interface juga bisa dibuat sealed dengan `sealed interface`.
