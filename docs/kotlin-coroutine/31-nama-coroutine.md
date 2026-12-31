# Memberi Nama Coroutine

`CoroutineName` memberi nama coroutine, berguna saat debugging.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    launch(CoroutineName("ronda-malam")) {
        println("Nama: ${coroutineContext[CoroutineName]?.name}")
    }
}
```

Hasilnya:

```text
Nama: ronda-malam
```

!!! tip
    Jalankan JVM dengan `-Dkotlinx.coroutines.debug` agar nama coroutine ikut tampil pada nama thread. Saat test JUnit, mode ini biasanya sudah aktif.
