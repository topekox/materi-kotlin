# State Flow

**StateFlow** adalah SharedFlow yang selalu menyimpan **satu nilai terkini**, dibaca lewat `value`. Cocok untuk menyimpan state.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() = runBlocking<Unit> {
    val stock = MutableStateFlow(10)
    val readOnly = stock.asStateFlow()

    val job = launch {
        readOnly.collect { println("Stok: $it") }
    }

    delay(50)
    stock.value = 9
    delay(50)
    stock.value = 9
    delay(50)
    stock.update { it - 1 }
    delay(50)

    println("Nilai terakhir: ${readOnly.value}")
    job.cancel()
}
```

Hasilnya:

```text
Stok: 10
Stok: 9
Stok: 8
Nilai terakhir: 8
```

Nilai yang sama tidak dikirim ulang. `update` mengubah nilai dengan aman dari banyak coroutine.
