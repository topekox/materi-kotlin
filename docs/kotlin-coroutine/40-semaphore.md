# Semaphore

**Semaphore** seperti Mutex, tetapi mengizinkan **beberapa** coroutine sekaligus.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.sync.Semaphore
import kotlinx.coroutines.sync.withPermit

fun main() = runBlocking<Unit> {
    val seats = Semaphore(2)
    var inside = 0
    var maximum = 0

    repeat(5) {
        launch {
            seats.withPermit {
                inside++
                maximum = maxOf(maximum, inside)
                delay(100)
                inside--
            }
        }
    }

    delay(1000)
    println("Paling banyak duduk bersamaan: $maximum")
}
```

Hasilnya:

```text
Paling banyak duduk bersamaan: 2
```

`Semaphore(2)` berarti hanya ada dua izin. Coroutine ketiga menunggu sampai salah satu yang sedang duduk mengembalikan izinnya. `withPermit` mengambil dan mengembalikan izin secara otomatis, walaupun terjadi error.
