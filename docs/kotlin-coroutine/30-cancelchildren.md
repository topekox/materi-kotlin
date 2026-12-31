# cancelChildren Function

`cancelChildren()` membatalkan semua anak tanpa membatalkan induknya. Sebaliknya `cancel()` pada induk membatalkan induk **dan** anaknya.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val parent = launch {
        repeat(3) {
            launch { delay(5000) }
        }
        delay(5000)
    }

    delay(100)
    println("Jumlah anak: ${parent.children.count()}")

    parent.cancelChildren()
    delay(100)
    println("Jumlah anak: ${parent.children.count()}")
    println("Induk aktif? ${parent.isActive}")

    parent.cancel()
}
```

Hasilnya:

```text
Jumlah anak: 3
Jumlah anak: 0
Induk aktif? true
```

Sebelum dibatalkan, induk memiliki tiga anak. Sesudahnya anak habis, tetapi induk masih aktif karena sedang menunggu `delay`-nya sendiri. Baris `parent.cancel()` di akhir menghentikan induk.
