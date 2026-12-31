# Coroutine Context

Setiap coroutine membawa **`CoroutineContext`**, kumpulan elemen. Elemen terpentingnya `Job` dan `CoroutineDispatcher`.

```kotlin
import kotlinx.coroutines.*
import kotlin.coroutines.ContinuationInterceptor

fun main() = runBlocking<Unit> {
    launch(Dispatchers.Default + CoroutineName("kasir")) {
        println(coroutineContext[CoroutineName]?.name)
        println(coroutineContext[ContinuationInterceptor])
        println(coroutineContext[Job]?.isActive)
    }.join()
}
```

Hasilnya:

```text
kasir
Dispatchers.Default
true
```

Elemen diambil dengan `coroutineContext[Kunci]`. Dispatcher disimpan dengan kunci `ContinuationInterceptor`.
