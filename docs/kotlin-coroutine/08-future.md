# Future

`Runnable` tidak mengembalikan nilai. Untuk kode yang mengembalikan nilai, pakai `Callable`. Hasil `submit` berupa **`Future<T>`**, yaitu nilai yang akan tersedia nanti.

```kotlin
import java.util.concurrent.Callable
import java.util.concurrent.Executors

fun main() {
    val pool = Executors.newFixedThreadPool(2)

    val price = pool.submit(Callable {
        Thread.sleep(500)
        7000
    })

    println("Sudah selesai? ${price.isDone}")
    println("Harga pecel: ${price.get()}")
    println("Sudah selesai? ${price.isDone}")

    pool.shutdown()
}
```

Hasilnya:

```text
Sudah selesai? false
Harga pecel: 7000
Sudah selesai? true
```

| Function | Kegunaan |
|---|---|
| `get()` | Menunggu lalu mengambil hasil |
| `isDone` | Apakah sudah selesai |
| `cancel(true)` | Membatalkan |
