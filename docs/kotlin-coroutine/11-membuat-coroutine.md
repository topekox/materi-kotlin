# Membuat Coroutine

Coroutine berjalan di dalam sebuah **scope**. Untuk awalan kita pakai `GlobalScope` dan function `launch`.

```kotlin
import kotlinx.coroutines.*

suspend fun hello() {
    delay(500)
    println("Halo dari coroutine")
}

@OptIn(DelicateCoroutinesApi::class)
fun main() {
    GlobalScope.launch {
        hello()
    }

    println("Main menunggu")
    Thread.sleep(1000)
    println("Selesai")
}
```

Hasilnya:

```text
Main menunggu
Halo dari coroutine
Selesai
```

!!! warning "GlobalScope"
    `GlobalScope` ditandai *delicate*, sehingga perlu `@OptIn`. Cara yang dianjurkan dibahas di [Coroutine Scope](26-coroutine-scope.md).
