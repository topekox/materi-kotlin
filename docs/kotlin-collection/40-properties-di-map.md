# Properties di Map

Properties bisa mengambil nilainya dari `Map` dengan `by`. Nama properties harus sama dengan key.

```kotlin
class Config(map: Map<String, Any>) {
    val village: String by map
    val population: Int by map
}

fun main() {
    val config = Config(mapOf("village" to "Sukamaju", "population" to 1200))

    println(config.village)
    println(config.population)
}
```

Output:

```text
Sukamaju
1200
```

Cara ini berguna untuk data dinamis, misalnya hasil membaca JSON.

!!! warning "Tipe diperiksa saat dibaca"
    Jika key tidak ada, atau tipe value berbeda (misalnya `1.0` untuk `Int`), exception baru muncul ketika properties dibaca.
