# yield Function

Di satu thread, pekerjaan panjang tanpa jeda membuat coroutine lain menunggu.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    launch {
        repeat(3) { println("Paijo $it") }
    }
    launch {
        repeat(3) { println("Bejo $it") }
    }
}
```

Hasilnya:

```text
Paijo 0
Paijo 1
Paijo 2
Bejo 0
Bejo 1
Bejo 2
```

`yield()` memberi giliran kepada coroutine lain.

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    launch {
        repeat(3) {
            println("Paijo $it")
            yield()
        }
    }
    launch {
        repeat(3) {
            println("Bejo $it")
            yield()
        }
    }
}
```

Hasilnya:

```text
Paijo 0
Bejo 0
Paijo 1
Bejo 1
Paijo 2
Bejo 2
```

`yield` juga memeriksa pembatalan.
