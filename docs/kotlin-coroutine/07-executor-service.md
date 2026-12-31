# Menggunakan Executor Service

Thread cukup berat (umumnya memesan ratusan KB sampai 1 MB memory). Membuatnya terus-menerus boros. **ExecutorService** mengelola sekumpulan thread (*thread pool*) yang dipakai ulang.

| Function di `Executors` | Jumlah thread |
|---|---|
| `newSingleThreadExecutor()` | 1 |
| `newFixedThreadPool(n)` | `n` |
| `newCachedThreadPool()` | Bertambah sesuai kebutuhan |

```mermaid
flowchart LR
    T["Tugas 1..4"] --> Q["Antrean"] --> P["Pool: 2 thread"]
```

Tugas yang belum kebagian thread menunggu di antrean.

```kotlin
import java.util.concurrent.Executors
import java.util.concurrent.TimeUnit

fun main() {
    val pool = Executors.newFixedThreadPool(2)

    repeat(4) { number ->
        pool.execute {
            Thread.sleep(200L + number * 50)
            println("Pesanan $number selesai di ${Thread.currentThread().name}")
        }
    }

    pool.shutdown()
    pool.awaitTermination(5, TimeUnit.SECONDS)
}
```

Hasilnya:

```text
Pesanan 0 selesai di pool-1-thread-1
Pesanan 1 selesai di pool-1-thread-2
Pesanan 2 selesai di pool-1-thread-1
Pesanan 3 selesai di pool-1-thread-2
```
