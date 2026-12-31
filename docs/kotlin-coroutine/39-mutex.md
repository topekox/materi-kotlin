# Mutex

Data yang diubah banyak coroutine sekaligus bisa rusak (**race condition**). Sebisa mungkin pakai data immutable.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    var cash = 0

    withContext(Dispatchers.Default) {
        repeat(100) {
            launch {
                repeat(1000) { cash++ }
            }
        }
    }

    println("Harusnya 100000, hasilnya $cash")
}
```

Hasilnya:

```text
Harusnya 100000, hasilnya 52841
```

Hasilnya bisa berbeda setiap dijalankan.

## Mengunci dengan Mutex

**Mutex** memastikan hanya satu coroutine yang menjalankan blok tersebut pada satu saat.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock

fun main() = runBlocking<Unit> {
    var cash = 0
    val mutex = Mutex()

    withContext(Dispatchers.Default) {
        repeat(100) {
            launch {
                repeat(1000) {
                    mutex.withLock { cash++ }
                }
            }
        }
    }

    println("Harusnya 100000, hasilnya $cash")
}
```

Hasilnya:

```text
Harusnya 100000, hasilnya 100000
```
