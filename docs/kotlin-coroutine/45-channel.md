# Channel

**Channel** mengalirkan data antar coroutine, mirip antrean: ada yang `send()` dan ada yang `receive()`.

```mermaid
flowchart LR
    S["Sender"] -->|send| C["Channel"] -->|receive| R["Receiver"]
```

Secara bawaan channel tidak menyimpan data: `send` **menangguhkan** (bukan memblokir thread) sampai ada penerima, dan `receive` menangguhkan sampai ada data. `close()` menandai tidak ada data lagi.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.Channel

fun main() = runBlocking<Unit> {
    val channel = Channel<String>()

    launch {
        channel.send("Surat untuk Paijo")
        channel.send("Surat untuk Bejo")
        channel.close()
    }

    for (letter in channel) {
        println(letter)
    }
    println("Pos tutup")
}
```

Hasilnya:

```text
Surat untuk Paijo
Surat untuk Bejo
Pos tutup
```
