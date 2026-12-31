# Channel Buffer Overflow

Jika buffer penuh, `BufferOverflow` menentukan yang terjadi:

| Nilai | Perilaku |
|---|---|
| `SUSPEND` (bawaan) | Pengirim ditangguhkan |
| `DROP_OLDEST` | Data terlama dibuang |
| `DROP_LATEST` | Data yang baru dikirim dibuang |

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.BufferOverflow
import kotlinx.coroutines.channels.Channel

fun main() = runBlocking<Unit> {
    for (strategy in listOf(BufferOverflow.DROP_OLDEST, BufferOverflow.DROP_LATEST)) {
        val channel = Channel<Int>(capacity = 2, onBufferOverflow = strategy)
        for (number in 1..5) channel.send(number)
        channel.close()

        val received = mutableListOf<Int>()
        for (number in channel) received.add(number)
        println("$strategy: $received")
    }
}
```

Hasilnya:

```text
DROP_OLDEST: [4, 5]
DROP_LATEST: [1, 2]
```
