# produce Function

`produce` membuat coroutine sekaligus channel pengirimnya. Hasilnya `ReceiveChannel`, yang hanya bisa dipakai menerima. Channel ditutup otomatis saat blok selesai.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.*

@OptIn(ExperimentalCoroutinesApi::class)
fun main() = runBlocking<Unit> {
    val eggs: ReceiveChannel<Int> = produce {
        for (number in 1..3) send(number)
    }

    eggs.consumeEach { println("Telur ke-$it") }
}
```

Hasilnya:

```text
Telur ke-1
Telur ke-2
Telur ke-3
```

`consumeEach` membaca semua data sampai channel ditutup. Perulangan `for (egg in eggs)` juga bisa dipakai.
