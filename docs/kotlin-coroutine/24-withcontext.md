# withContext Function

`withContext` menjalankan satu blok dengan context lain, misalnya dispatcher berbeda, lalu kembali membawa hasilnya.

```kotlin
import kotlinx.coroutines.*
import java.util.concurrent.Executors

fun main() {
    val database = Executors.newSingleThreadExecutor { Thread(it, "database") }
        .asCoroutineDispatcher()

    database.use {
        runBlocking {
            println("Awal: ${Thread.currentThread().name}")
            val name = withContext(database) {
                println("Mengambil data: ${Thread.currentThread().name}")
                "Tumini"
            }
            println("$name diterima di ${Thread.currentThread().name}")
        }
    }
}
```

Hasilnya:

```text
Awal: main
Mengambil data: database
Tumini diterima di main
```

Perhatikan nama thread: coroutine pindah ke thread `database` hanya selama blok `withContext`, lalu kembali ke `main`. Tidak ada coroutine baru yang perlu di-`join`, dan kodenya tetap terbaca berurutan.
