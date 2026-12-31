# Coroutine Scope

**Scope** adalah siklus hidup coroutine. `launch` dan `async` adalah extension function milik `CoroutineScope`. Membatalkan scope membatalkan semua coroutine di dalamnya.

`GlobalScope` tidak dianjurkan karena hidup selama aplikasi dan sulit dibatalkan. Buat scope sendiri:

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val scope = CoroutineScope(Dispatchers.Default + Job())

    scope.launch {
        delay(2000)
        println("Tidak tercetak")
    }
    scope.launch {
        delay(100)
        println("Sempat jalan")
    }

    delay(500)
    scope.cancel()
    println("Scope aktif? ${scope.isActive}")
}
```

Hasilnya:

```text
Sempat jalan
Scope aktif? false
```
