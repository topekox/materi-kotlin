# Broadcast Channel

Data di channel hanya diterima **satu** penerima. Dulu, agar semua penerima mendapat data, dipakai `BroadcastChannel` dan function `broadcast`.

!!! warning "Sudah tidak dipakai"
    `BroadcastChannel` sudah usang dan tidak bisa lagi dipakai di kode biasa pada versi coroutine sekarang. Penggantinya [`SharedFlow`](54-shared-flow.md).

```mermaid
flowchart LR
    S["Pengirim"] --> F["SharedFlow"]
    F --> A["Paijo"]
    F --> B["Bejo"]
```

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() = runBlocking<Unit> {
    val speaker = MutableSharedFlow<String>()

    val listeners = listOf("Paijo", "Bejo").map { name ->
        launch {
            speaker.take(2).collect { println("$name mendengar: $it") }
        }
    }

    delay(100)
    speaker.emit("Kerja bakti")
    speaker.emit("Jam 7 pagi")
    listeners.joinAll()
}
```

Hasilnya:

```text
Paijo mendengar: Kerja bakti
Bejo mendengar: Kerja bakti
Paijo mendengar: Jam 7 pagi
Bejo mendengar: Jam 7 pagi
```
