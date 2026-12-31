# Pengenalan Coroutine

Thread hanya mengerjakan satu hal sampai selesai. **Coroutine** memungkinkan satu thread mengerjakan banyak pekerjaan bergantian.

```mermaid
flowchart TD
    T["1 Thread"] --> A["Coroutine Paijo"]
    T --> B["Coroutine Bejo"]
    T --> C["Coroutine Tumini"]
```

Coroutine sering disebut *lightweight thread*, walaupun sebenarnya bukan thread. Ia murah, sehingga bisa dibuat ribuan.

## Suspend Function

`Thread.sleep()` **memblokir** thread. Function berkata kunci `suspend` bisa **menangguhkan** pekerjaan tanpa memblokir thread, misalnya `delay()`.

`suspend` function hanya bisa dipanggil dari `suspend` function lain atau dari coroutine.

```kotlin
import kotlinx.coroutines.*

suspend fun brewCoffee() {
    delay(500)
    println("Kopi Mbah Karyo siap")
}

fun main() = runBlocking<Unit> {
    brewCoffee()
}
```

Hasilnya:

```text
Kopi Mbah Karyo siap
```

`runBlocking` menjembatani kode biasa dengan coroutine.
