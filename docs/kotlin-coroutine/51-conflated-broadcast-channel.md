# Conflated Broadcast Channel

`ConflatedBroadcastChannel` membuat penerima yang lambat hanya mendapat data **terbaru**.

!!! warning "Sudah tidak dipakai"
    Kelas ini ikut usang bersama `BroadcastChannel`. Penggantinya [`StateFlow`](55-state-flow.md).

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() = runBlocking<Unit> {
    val price = MutableStateFlow(1000)

    val job = launch {
        price.collect {
            println("Harga terlihat: $it")
            delay(200)
        }
    }

    delay(50)
    price.value = 2000
    price.value = 3000
    delay(500)
    job.cancel()
}
```

Hasilnya:

```text
Harga terlihat: 1000
Harga terlihat: 3000
```

Harga `2000` terlewat karena sudah tergantikan sebelum penerima siap.
