# Non Cancellable Coroutine

Di blok `finally`, coroutine sudah berstatus dibatalkan. Memanggil suspend function di sana langsung gagal.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val job = launch {
        try {
            delay(5000)
        } finally {
            println("Aktif? $isActive")
            delay(100)
            println("Baris ini tidak tercetak")
        }
    }

    delay(100)
    job.cancelAndJoin()
}
```

Hasilnya:

```text
Aktif? false
```

Jika merapikan butuh suspend function, bungkus dengan `withContext(NonCancellable)`.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val job = launch {
        try {
            delay(5000)
        } finally {
            withContext(NonCancellable) {
                delay(100)
                println("Uang kas tetap disimpan")
            }
        }
    }

    delay(100)
    job.cancelAndJoin()
}
```

Hasilnya:

```text
Uang kas tetap disimpan
```
