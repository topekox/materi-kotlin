# Async Function

`async` membuat coroutine yang mengembalikan **`Deferred<T>`**, turunan `Job` yang membawa nilai. Ambil nilainya dengan `await()`.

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
        val rice = async { getRice() }
        val egg = async { getEgg() }
        println("Total: ${rice.await() + egg.await()}")
    }
    println("Waktu: sekitar ${time / 1000} detik")
}
```

Hasilnya:

```text
Total: 8000
Waktu: sekitar 1 detik
```

`Deferred` mirip `Future` atau *Promise* di bahasa lain.
