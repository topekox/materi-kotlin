# awaitAll Function

`awaitAll` menunggu banyak `Deferred` dan mengembalikan `List` hasilnya, sesuai urutan asalnya.

```kotlin
import kotlinx.coroutines.*

suspend fun price(item: String, wait: Long): String {
    delay(wait)
    return "$item siap"
}

fun main() = runBlocking<Unit> {
    val orders = awaitAll(
        async { price("Soto", 600) },
        async { price("Rawon", 200) },
        async { price("Pecel", 400) }
    )

    println(orders)
}
```

Hasilnya:

```text
[Soto siap, Rawon siap, Pecel siap]
```

Rawon selesai paling dulu, tetapi tetap berada di posisi kedua pada hasil. Jika salah satu `Deferred` gagal, `awaitAll` langsung melempar exception tersebut.
