# Coroutine Sangat Ringan

Kita bandingkan dengan membuat 10.000 coroutine yang masing-masing menunggu 1 detik.

```kotlin
import kotlinx.coroutines.*
import kotlin.system.measureTimeMillis

fun main() {
    var finished = 0

    val time = measureTimeMillis {
        runBlocking {
            repeat(10_000) {
                launch {
                    delay(1000)
                    finished++
                }
            }
        }
    }

    println("Selesai: $finished coroutine")
    println("Waktu: sekitar ${time / 1000} detik")
}
```

Hasilnya:

```text
Selesai: 10000 coroutine
Waktu: sekitar 1 detik
```

Semuanya menunggu bersamaan di satu thread, sehingga total waktunya tetap sekitar satu detik. Membuat 10.000 thread jauh lebih mahal.

`finished++` aman di sini karena semua coroutine berjalan di satu thread milik `runBlocking`.
