# Actor

`actor` kebalikan `produce`: membuat coroutine sekaligus channel **penerima**. Data di dalam actor hanya diubah oleh satu coroutine, sehingga aman tanpa lock.

```mermaid
flowchart LR
    A["Coroutine 1"] -->|pesan| M["Mailbox"]
    B["Coroutine 2"] -->|pesan| M
    M --> C["Actor: memegang data"]
```

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.actor

@OptIn(ObsoleteCoroutinesApi::class)
fun main() = runBlocking<Unit> {
    val treasurer = actor<Int> {
        var total = 0
        for (money in channel) total += money
        println("Total iuran: $total")
    }

    coroutineScope {
        repeat(100) {
            launch(Dispatchers.Default) { treasurer.send(1000) }
        }
    }
    treasurer.close()
}
```

Hasilnya:

```text
Total iuran: 100000
```

!!! warning
    `actor` ditandai *obsolete* dan suatu saat akan diganti, sehingga perlu `@OptIn`.
