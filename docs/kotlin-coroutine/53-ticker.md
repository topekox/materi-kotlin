# ticker Function

`ticker` membuat channel yang mengirim `Unit` secara berkala.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.ticker

@OptIn(ObsoleteCoroutinesApi::class)
fun main() = runBlocking<Unit> {
    val clock = ticker(delayMillis = 200)

    repeat(3) {
        clock.receive()
        println("Tong ke-${it + 1}")
    }
    clock.cancel()
}
```

Hasilnya:

```text
Tong ke-1
Tong ke-2
Tong ke-3
```

!!! warning
    `ticker` juga ditandai *obsolete*. Untuk kasus sederhana, `flow` dengan `delay` di dalam perulangan sudah cukup.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() = runBlocking<Unit> {
    val clock = flow {
        while (true) {
            delay(200)
            emit(Unit)
        }
    }

    clock.take(3).collect { println("Tong") }
}
```

Hasilnya:

```text
Tong
Tong
Tong
```
