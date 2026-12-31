# Coroutine Parent & Child

Coroutine yang dibuat di dalam coroutine lain juga menjadi anak. Induk **menunggu semua anaknya** sebelum dianggap selesai.

```mermaid
flowchart TD
    P["Induk"] --> A["Anak 1"]
    P --> B["Anak 2"]
```

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val parent = launch {
        launch {
            delay(400)
            println("Anak Paijo selesai")
        }
        launch {
            delay(200)
            println("Anak Bejo selesai")
        }
        println("Kode induk habis")
    }

    parent.join()
    println("Induk selesai")
}
```

Hasilnya:

```text
Kode induk habis
Anak Bejo selesai
Anak Paijo selesai
Induk selesai
```
