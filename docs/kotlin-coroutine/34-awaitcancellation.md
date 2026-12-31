# awaitCancellation Function

`awaitCancellation()` menangguhkan coroutine sampai dibatalkan. Cocok untuk coroutine yang harus tetap hidup lalu merapikan saat dihentikan.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val job = launch {
        try {
            println("Kentongan siaga")
            awaitCancellation()
        } finally {
            println("Ronda selesai")
        }
    }

    delay(500)
    println("Masih aktif? ${job.isActive}")
    job.cancelAndJoin()
}
```

Hasilnya:

```text
Kentongan siaga
Masih aktif? true
Ronda selesai
```

Tanpa `awaitCancellation()`, coroutine langsung selesai setelah mencetak baris pertama. Dengan function ini ia menunggu terus, dan blok `finally` berjalan saat dibatalkan.
