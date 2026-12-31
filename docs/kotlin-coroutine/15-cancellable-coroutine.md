# Cancellable Coroutine

Pembatalan bersifat **kooperatif**. Semua suspend function di `kotlinx.coroutines` bisa dibatalkan, tetapi kode yang tidak pernah memeriksa status tidak akan berhenti.

## Tidak Bisa Dibatalkan

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val job = launch(Dispatchers.Default) {
        repeat(3) { number ->
            Thread.sleep(200)
            println("Masih bekerja $number")
        }
    }

    delay(100)
    job.cancel()
    job.join()
    println("Selesai")
}
```

Hasilnya:

```text
Masih bekerja 0
Masih bekerja 1
Masih bekerja 2
Selesai
```

Walaupun sudah `cancel()`, semua pekerjaan tetap berjalan.

## Bisa Dibatalkan

Periksa `isActive`, atau panggil `ensureActive()` yang melempar `CancellationException` jika sudah dibatalkan.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val job = launch(Dispatchers.Default) {
        repeat(3) { number ->
            ensureActive()
            Thread.sleep(200)
            println("Masih bekerja $number")
        }
    }

    delay(100)
    job.cancel()
    job.join()
    println("Selesai")
}
```

Hasilnya:

```text
Masih bekerja 0
Selesai
```

Pekerjaan yang sedang berjalan diselesaikan dulu, lalu berhenti pada pemeriksaan berikutnya.
