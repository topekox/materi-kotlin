# Exception Handler di Job vs Supervisor Job

Exception pada anak diteruskan ke induk. Karena itu, handler yang dipasang pada **anak di dalam coroutine lain tidak dipakai**.

```kotlin
import kotlinx.coroutines.*

@OptIn(DelicateCoroutinesApi::class)
fun main() = runBlocking<Unit> {
    val parentHandler = CoroutineExceptionHandler { _, error ->
        println("Handler induk: ${error.message}")
    }
    val childHandler = CoroutineExceptionHandler { _, error ->
        println("Handler anak: ${error.message}")
    }

    GlobalScope.launch(parentHandler) {
        launch(childHandler) {
            throw IllegalStateException("piring pecah")
        }
    }.join()
}
```

Hasilnya:

```text
Handler induk: piring pecah
```

Agar handler anak dipakai, anak harus berada langsung di bawah supervisor:

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val childHandler = CoroutineExceptionHandler { _, error ->
        println("Handler anak: ${error.message}")
    }

    supervisorScope {
        launch(childHandler) {
            throw IllegalStateException("gelas pecah")
        }
    }
}
```

Hasilnya:

```text
Handler anak: gelas pecah
```
