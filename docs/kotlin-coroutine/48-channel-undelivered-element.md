# Channel Undelivered Element

`onUndeliveredElement` dipanggil untuk data yang tidak sampai, misalnya dikirim ke channel yang sudah ditutup. Mengirim ke channel tertutup juga melempar `ClosedSendChannelException`.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.Channel
import kotlinx.coroutines.channels.ClosedSendChannelException

fun main() = runBlocking<Unit> {
    val channel = Channel<String>(onUndeliveredElement = {
        println("Tidak terkirim: $it")
    })
    channel.close()

    try {
        channel.send("Undangan untuk Neng Euis")
    } catch (error: ClosedSendChannelException) {
        println("Channel sudah ditutup")
    }
}
```

Hasilnya:

```text
Tidak terkirim: Undangan untuk Neng Euis
Channel sudah ditutup
```
