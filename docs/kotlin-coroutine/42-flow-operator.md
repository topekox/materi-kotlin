# Flow Operator

Flow punya operator mirip Collection, seperti `map`, `filter`, dan `reduce`, dan boleh memanggil suspend function.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

suspend fun withTax(price: Int): Int {
    delay(50)
    return price + price / 10
}

fun main() = runBlocking<Unit> {
    flowOf(1000, 2000, 3000, 4000)
        .filter { it > 1000 }
        .map { withTax(it) }
        .collect { println(it) }

    val total = (1..4).asFlow().reduce { sum, value -> sum + value }
    println("Total: $total")
}
```

Hasilnya:

```text
2200
3300
4400
Total: 10
```

`filter` membuang `1000`, lalu `map` menambahkan pajak 10% lewat suspend function `withTax`. Operator seperti `map` dan `filter` belum menjalankan apa pun sampai ada operator akhir seperti `collect` atau `reduce`.
