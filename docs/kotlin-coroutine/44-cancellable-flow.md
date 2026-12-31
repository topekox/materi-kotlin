# Cancellable Flow

Flow berjalan di coroutine, sehingga bisa dibatalkan dengan `cancel()`. Flow buatan `flow { }` memeriksa pembatalan setiap kali `emit`.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() = runBlocking<Unit> {
    val numbers = flow {
        for (number in 1..5) emit(number)
    }

    launch {
        numbers.collect {
            println("Terima $it")
            if (it == 3) cancel()
        }
    }.join()

    println("Selesai")
}
```

Hasilnya:

```text
Terima 1
Terima 2
Terima 3
Selesai
```

## Tidak Selalu Berhenti

`asFlow()` tidak memeriksa pembatalan. Jika tidak ada suspend function di jalurnya, flow tetap berjalan sampai habis.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() = runBlocking<Unit> {
    launch {
        (1..5).asFlow().collect {
            println("Terima $it")
            if (it == 3) cancel()
        }
    }.join()
}
```

Hasilnya:

```text
Terima 1
Terima 2
Terima 3
Terima 4
Terima 5
```

Tambahkan operator `cancellable()`:

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() = runBlocking<Unit> {
    launch {
        (1..5).asFlow().cancellable().collect {
            println("Terima $it")
            if (it == 3) cancel()
        }
    }.join()
}
```

Hasilnya:

```text
Terima 1
Terima 2
Terima 3
```
