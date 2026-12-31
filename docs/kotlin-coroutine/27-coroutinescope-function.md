# coroutineScope Function

`coroutineScope` menggabungkan beberapa pekerjaan dalam satu suspend function. Ia menunggu semua anaknya selesai, dan jika satu gagal, yang lain dibatalkan.

```kotlin
import kotlinx.coroutines.*

suspend fun totalPrice(): Int = coroutineScope {
    val rice = async {
        delay(500)
        5000
    }
    val tea = async {
        delay(500)
        3000
    }
    rice.await() + tea.await()
}

fun main() = runBlocking<Unit> {
    println("Total: ${totalPrice()}")
}
```

Hasilnya:

```text
Total: 8000
```
