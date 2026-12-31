# select Function

`select` menunggu beberapa sumber dan mengambil yang **pertama** siap.

## Untuk Deferred

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.selects.select

fun main() = runBlocking<Unit> {
    val slow = async {
        delay(500)
        "Ojek Cak Karjo"
    }
    val fast = async {
        delay(100)
        "Ojek Bams"
    }

    val winner = select {
        slow.onAwait { it }
        fast.onAwait { it }
    }
    println("Datang duluan: $winner")

    slow.cancel()
}
```

Hasilnya:

```text
Datang duluan: Ojek Bams
```

## Untuk Channel

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.*
import kotlinx.coroutines.selects.select

@OptIn(ExperimentalCoroutinesApi::class)
fun main() = runBlocking<Unit> {
    val morning = produce {
        delay(100)
        send("Sayur pagi")
    }
    val noon = produce {
        delay(300)
        send("Sayur siang")
    }

    repeat(2) { turn ->
        val message = select {
            if (turn == 0) {
                morning.onReceive { value -> value }
            }
            noon.onReceive { value -> value }
        }
        println(message)
    }
}
```

Hasilnya:

```text
Sayur pagi
Sayur siang
```

`morning` hanya dipilih pada giliran pertama, karena setelah datanya habis channel itu tertutup dan `onReceive` pada channel tertutup akan error.
