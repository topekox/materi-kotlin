# Setelah Coroutine di Cancel

Pembatalan berupa `CancellationException`, sehingga kita bisa memakai `try` dan `finally` untuk merapikan.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val job = launch {
        try {
            println("Warung buka")
            delay(5000)
        } finally {
            println("Warung ditutup rapi")
        }
    }

    delay(100)
    job.cancelAndJoin()
}
```

Hasilnya:

```text
Warung buka
Warung ditutup rapi
```

`cancelAndJoin()` sama dengan `cancel()` lalu `join()`.

!!! warning
    Jika menangkap `Exception` secara umum, lempar ulang `CancellationException` agar pembatalan tidak tertelan.
