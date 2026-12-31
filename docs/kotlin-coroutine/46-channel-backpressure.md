# Channel Backpressure

Jika pengirim lebih cepat daripada penerima, pengirim ditahan. Inilah **backpressure**. Buffer (`capacity`) memberi ruang antrean.

| Konstanta | Kapasitas |
|---|---|
| `Channel.RENDEZVOUS` (bawaan) | 0, tanpa buffer |
| `Channel.BUFFERED` | 64, bisa diubah lewat system property |
| `Channel.UNLIMITED` | `Int.MAX_VALUE` |
| `Channel.CONFLATED` | 1, hanya menyimpan data terbaru |

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.Channel

fun main() = runBlocking<Unit> {
    for ((label, capacity) in listOf("RENDEZVOUS" to Channel.RENDEZVOUS, "UNLIMITED" to Channel.UNLIMITED)) {
        val channel = Channel<Int>(capacity)
        var sent = 0

        val sender = launch {
            repeat(5) {
                channel.send(it)
                sent++
            }
        }

        delay(100)
        println("$label terkirim sebelum diterima: $sent")
        sender.cancel()
    }

    val latest = Channel<Int>(Channel.CONFLATED)
    repeat(5) { latest.send(it) }
    println("CONFLATED menerima: ${latest.receive()}")
}
```

Hasilnya:

```text
RENDEZVOUS terkirim sebelum diterima: 0
UNLIMITED terkirim sebelum diterima: 5
CONFLATED menerima: 4
```
