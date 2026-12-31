# Multiple Thread

Kita bisa membuat banyak thread, dan semuanya berjalan sendiri-sendiri.

```kotlin
import kotlin.concurrent.thread

fun main() {
    val names = listOf("Paijo", "Bejo", "Tumini")

    val threads = names.mapIndexed { index, name ->
        thread {
            Thread.sleep(300L * (3 - index))
            println("$name selesai di ${Thread.currentThread().name}")
        }
    }

    println("Menunggu semua thread")
    threads.forEach { it.join() }
    println("Semua selesai")
}
```

Hasilnya:

```text
Menunggu semua thread
Tumini selesai di Thread-2
Bejo selesai di Thread-1
Paijo selesai di Thread-0
Semua selesai
```

Urutan selesai mengikuti lama pekerjaan, bukan urutan dibuat.

Tiap thread sengaja diberi lama tidur berbeda: Paijo 900 ms, Bejo 600 ms, Tumini 300 ms. `join()` dipanggil untuk semua thread agar `Semua selesai` tercetak paling akhir.
