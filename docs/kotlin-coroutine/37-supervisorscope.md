# supervisorScope Function

`supervisorScope` memberi perilaku supervisor di dalam suspend function, tanpa membuat scope sendiri.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    supervisorScope {
        val handler = CoroutineExceptionHandler { _, error ->
            println("Gagal: ${error.message}")
        }

        launch(handler) {
            throw IllegalStateException("nasi gosong")
        }
        launch {
            delay(200)
            println("Sayur tetap matang")
        }
    }
    println("Selesai")
}
```

Hasilnya:

```text
Gagal: nasi gosong
Sayur tetap matang
Selesai
```

`supervisorScope` menunggu semua anaknya. Kegagalan memasak nasi tidak membatalkan sayur, sehingga `Selesai` baru tercetak setelah sayur matang.
