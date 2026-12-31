# Membuat Thread

Kotlin memakai thread milik Java. Kode yang dijalankan ditulis dalam `Runnable`, lalu thread dimulai dengan `start()`.

```kotlin
fun main() {
    val runnable = Runnable {
        Thread.sleep(500)
        println("Paijo selesai di ${Thread.currentThread().name}")
    }

    val thread = Thread(runnable)
    thread.start()

    println("Main lanjut tanpa menunggu")
}
```

Hasilnya:

```text
Main lanjut tanpa menunggu
Paijo selesai di Thread-0
```

Thread baru berjalan sendiri, sehingga `main` tidak menunggunya.

## Function thread()

Kotlin punya cara yang lebih singkat:

```kotlin
import kotlin.concurrent.thread

fun main() {
    val worker = thread {
        println("Bejo bekerja di ${Thread.currentThread().name}")
    }
    worker.join()
    println("Selesai")
}
```

Hasilnya:

```text
Bejo bekerja di Thread-0
Selesai
```

`join()` membuat thread pemanggil menunggu sampai `worker` selesai.
