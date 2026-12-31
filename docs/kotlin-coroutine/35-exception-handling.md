# Exception Handling

Perilaku exception berbeda antara `launch` dan `async`:

| Builder | Exception muncul di |
|---|---|
| `launch` | Tidak muncul di `join()`; diteruskan ke handler |
| `async` | Muncul saat `await()` |

```kotlin
import kotlinx.coroutines.*

@OptIn(DelicateCoroutinesApi::class)
fun main() = runBlocking<Unit> {
    val handler = CoroutineExceptionHandler { _, error ->
        println("Handler: ${error.message}")
    }

    val job = GlobalScope.launch(handler) {
        throw IllegalStateException("kompor mati")
    }
    job.join()
    println("join tidak melempar")

    val result = GlobalScope.async<Int> {
        throw IllegalStateException("gas habis")
    }
    try {
        result.await()
    } catch (error: IllegalStateException) {
        println("await melempar: ${error.message}")
    }
}
```

Hasilnya:

```text
Handler: kompor mati
join tidak melempar
await melempar: gas habis
```

`CoroutineExceptionHandler` hanya berlaku untuk `launch`. `CancellationException` tidak diteruskan ke handler.
