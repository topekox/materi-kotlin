# Timeout

`withTimeout` membatalkan pekerjaan yang terlalu lama dan melempar `TimeoutCancellationException`.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    try {
        withTimeout(500) {
            println("Menunggu pesanan")
            delay(2000)
        }
    } catch (error: TimeoutCancellationException) {
        println("Kelamaan, Bu Ratna pulang")
    }
}
```

Hasilnya:

```text
Menunggu pesanan
Kelamaan, Bu Ratna pulang
```

`withTimeoutOrNull` tidak melempar exception, hanya mengembalikan `null`.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val order = withTimeoutOrNull(500) {
        delay(2000)
        "Sate"
    }

    println("Pesanan: ${order ?: "belum datang"}")
}
```

Hasilnya:

```text
Pesanan: belum datang
```

Pilih `withTimeout` jika keterlambatan dianggap kesalahan, dan `withTimeoutOrNull` jika keterlambatan adalah keadaan biasa yang bisa diberi nilai pengganti.
