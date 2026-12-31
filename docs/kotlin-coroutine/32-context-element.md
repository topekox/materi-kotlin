# Menggabungkan Context Element

Elemen context digabung dengan operator `+`.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val context = Dispatchers.IO + CoroutineName("kurir")

    launch(context) {
        println(coroutineContext[CoroutineName]?.name)
    }.join()

    withContext(context + CoroutineName("kasir")) {
        println(coroutineContext[CoroutineName]?.name)
    }
}
```

Hasilnya:

```text
kurir
kasir
```

Elemen dengan kunci yang sama ditimpa oleh yang terakhir.
