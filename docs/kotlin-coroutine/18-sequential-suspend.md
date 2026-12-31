# Sequential Suspend Function

Suspend function **tidak otomatis bersamaan**. Pemanggilan biasa berjalan berurutan.

```kotlin
import kotlinx.coroutines.*
import kotlin.system.measureTimeMillis

suspend fun getRice(): Int {
    delay(1000)
    return 5000
}

suspend fun getEgg(): Int {
    delay(1000)
    return 3000
}

fun main() = runBlocking<Unit> {
    val time = measureTimeMillis {
        println("Total: ${getRice() + getEgg()}")
    }
    println("Waktu: sekitar ${time / 1000} detik")
}
```

Hasilnya:

```text
Total: 8000
Waktu: sekitar 2 detik
```

`launch` bisa membuatnya bersamaan, tetapi `Job` tidak membawa nilai hasil. Untuk itu ada `async`.
