# Membuat Coroutine Dispatcher

Kita bisa membuat dispatcher sendiri dari `ExecutorService`, misalnya untuk memisahkan thread tiap bagian aplikasi.

```kotlin
import kotlinx.coroutines.*
import java.util.concurrent.Executors

fun main() = runBlocking<Unit> {
    val kitchen = Executors.newSingleThreadExecutor { task ->
        Thread(task, "dapur")
    }.asCoroutineDispatcher()

    kitchen.use { dispatcher ->
        launch(dispatcher) {
            println("Memasak di ${Thread.currentThread().name}")
        }.join()
    }
}
```

Hasilnya:

```text
Memasak di dapur
```

`use` menutup dispatcher setelah selesai. Tanpa ditutup, thread-nya tetap hidup.
