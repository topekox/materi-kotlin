# Coroutine Dispatcher

**Dispatcher** menentukan thread mana yang menjalankan coroutine.

| Dispatcher | Kegunaan |
|---|---|
| `Dispatchers.Default` | Pekerjaan CPU-bound. Thread sebanyak jumlah core, minimal 2 |
| `Dispatchers.IO` | Pekerjaan I/O yang memblokir. Berbagi thread dengan `Default` |
| `Dispatchers.Main` | Thread UI (Android, Swing), perlu library tambahan |
| `Dispatchers.Unconfined` | Tidak terikat thread tertentu |

Tanpa parameter, coroutine mengikuti dispatcher induknya (*confined*).

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    launch(Dispatchers.Default) {
        println("Default: ${Thread.currentThread().name}")
    }.join()

    launch(Dispatchers.IO) {
        println("IO: ${Thread.currentThread().name}")
    }.join()
}
```

Hasilnya:

```text
Default: DefaultDispatcher-worker-1
IO: DefaultDispatcher-worker-1
```

## Unconfined dan Confined

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val unconfined = launch(Dispatchers.Unconfined) {
        println("Unconfined awal: ${Thread.currentThread().name}")
        delay(100)
        println("Unconfined lanjut: ${Thread.currentThread().name}")
    }
    val confined = launch {
        println("Confined awal: ${Thread.currentThread().name}")
        delay(200)
        println("Confined lanjut: ${Thread.currentThread().name}")
    }
    joinAll(unconfined, confined)
}
```

Hasilnya:

```text
Unconfined awal: main
Confined awal: main
Unconfined lanjut: kotlinx.coroutines.DefaultExecutor
Confined lanjut: main
```

`Unconfined` bisa berpindah thread setelah suspend, sedangkan *confined* tetap kembali ke thread induknya.
