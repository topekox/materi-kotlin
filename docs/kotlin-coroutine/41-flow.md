# Asynchronous Flow

`launch` tidak mengembalikan nilai, `async` mengembalikan satu nilai. **Flow** mengembalikan **banyak nilai** bertahap.

- `flow { }` membuat flow.
- `emit()` mengirim data.
- `collect()` menerima data.

Flow bersifat **cold**: kodenya baru berjalan saat di-`collect`.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() = runBlocking<Unit> {
    val orders = flow {
        println("Flow mulai")
        for (item in listOf("Soto", "Rawon")) {
            delay(100)
            emit(item)
        }
    }

    println("Belum di-collect")
    orders.collect { println("Terima $it") }
}
```

Hasilnya:

```text
Belum di-collect
Flow mulai
Terima Soto
Terima Rawon
```
