# joinAll Function

`joinAll` menunggu beberapa `Job` sekaligus, tanpa memanggil `join()` satu per satu.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val first = launch {
        delay(600)
        println("Paijo selesai menyapu")
    }
    val second = launch {
        delay(300)
        println("Bejo selesai mencuci")
    }

    joinAll(first, second)
    println("Warung bersih")
}
```

Hasilnya:

```text
Bejo selesai mencuci
Paijo selesai menyapu
Warung bersih
```

Kedua pekerjaan berjalan bersamaan, sehingga total waktunya mengikuti yang paling lama (sekitar 600 ms), bukan jumlah keduanya. Bejo selesai lebih dulu karena waktunya lebih singkat.
