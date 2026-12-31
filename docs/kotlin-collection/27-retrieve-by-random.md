# Retrieve by Random

`random()` mengambil satu data secara acak.

```kotlin
fun main() {
    val watchmen = listOf("Paijo", "Bejo", "Tumini")

    println("Ronda malam ini: ${watchmen.random()}")
    println(emptyList<String>().randomOrNull())
}
```

Contoh output (nama bisa berbeda setiap dijalankan):

```text
Ronda malam ini: Bejo
null
```

`random()` pada collection kosong melempar exception, sedangkan `randomOrNull()` menghasilkan `null`.
