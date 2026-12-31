# Flow Exception

Exception di flow menghentikan alirannya. Tangkap dengan operator `catch`, dan pakai `onCompletion` sebagai pengganti `finally`.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() = runBlocking<Unit> {
    flow {
        emit(1)
        emit(2)
        emit(3)
    }
        .map {
            check(it < 3) { "stok habis di $it" }
            it
        }
        .onEach { println("Terima $it") }
        .catch { println("Error: ${it.message}") }
        .onCompletion { println("Flow selesai") }
        .collect()
}
```

Hasilnya:

```text
Terima 1
Terima 2
Error: stok habis di 3
Flow selesai
```

`catch` hanya menangkap error dari bagian **di atasnya**.
