# Coroutine Scope Parent & Child

Scope di dalam scope lain menjadi **anak**. Anak mewarisi dispatcher induk, dan ikut dibatalkan bila induk dibatalkan.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val parent = CoroutineScope(Dispatchers.IO)

    parent.launch {
        coroutineScope {
            launch {
                println("Anak di ${Thread.currentThread().name.substringBefore("-")}")
                delay(5000)
                println("Tidak tercetak")
            }
        }
    }

    delay(300)
    parent.cancel()
    println("Induk dibatalkan, anak ikut berhenti")
}
```

Hasilnya:

```text
Anak di DefaultDispatcher
Induk dibatalkan, anak ikut berhenti
```

`Dispatchers.IO` berbagi thread dengan `Default`, sehingga namanya sama-sama `DefaultDispatcher`.
