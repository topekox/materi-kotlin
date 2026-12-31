# Shared Flow

**SharedFlow** adalah flow yang **hot**: data dikirim walaupun belum ada yang collect, dan bisa punya banyak penerima.

| | Flow | SharedFlow |
|---|---|---|
| Sifat | Cold | Hot |
| Penerima | Tiap `collect` menjalankan ulang | Banyak penerima berbagi data |
| Selesai | Bisa selesai | Tidak punya `close` |

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() = runBlocking<Unit> {
    val news = MutableSharedFlow<String>(replay = 1)
    val readOnly = news.asSharedFlow()

    news.emit("Berita lama")
    news.emit("Berita terbaru")

    val job = launch {
        readOnly.collect { println("Tumini membaca: $it") }
    }

    delay(100)
    news.emit("Berita susulan")
    delay(100)
    job.cancel()
}
```

Hasilnya:

```text
Tumini membaca: Berita terbaru
Tumini membaca: Berita susulan
```

`replay = 1` menyimpan satu data terakhir untuk penerima yang datang belakangan. Perilaku buffer penuh diatur dengan `extraBufferCapacity` dan `onBufferOverflow`.
