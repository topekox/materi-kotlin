# Job

`launch` mengembalikan **`Job`**, yang bisa dipakai untuk memulai, membatalkan, atau menunggu coroutine.

## Menunggu dengan join

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val job = launch {
        delay(500)
        println("Cak Karjo selesai memasak")
    }

    println("Menunggu...")
    job.join()
    println("Selesai? ${job.isCompleted}")
}
```

Hasilnya:

```text
Menunggu...
Cak Karjo selesai memasak
Selesai? true
```

## Membatalkan

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val job = launch {
        delay(2000)
        println("Tidak sempat tercetak")
    }

    delay(100)
    job.cancel()
    job.join()
    println("Dibatalkan? ${job.isCancelled}")
}
```

Hasilnya:

```text
Dibatalkan? true
```

## Menunda Start

Dengan `CoroutineStart.LAZY`, coroutine baru berjalan setelah `start()`.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val job = launch(start = CoroutineStart.LAZY) {
        println("Baru jalan setelah start")
    }

    delay(100)
    println("Sebelum start, aktif? ${job.isActive}")
    job.start()
    job.join()
}
```

Hasilnya:

```text
Sebelum start, aktif? false
Baru jalan setelah start
```
