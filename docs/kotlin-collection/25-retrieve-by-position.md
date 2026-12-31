# Retrieve by Position

Mengambil **satu** data berdasarkan posisi. Berguna juga untuk `Set`, yang tidak punya `[index]`.

```kotlin
fun main() {
    val names = setOf("Paijo", "Bejo", "Tumini")

    println(names.first())
    println(names.last())
    println(names.elementAt(1))
    println(names.elementAtOrNull(10))
    println(names.elementAtOrElse(10) { "Tidak ada" })
}
```

Output:

```text
Paijo
Tumini
Bejo
null
Tidak ada
```

`first()`, `last()`, dan `elementAt()` melempar exception jika datanya tidak ada.
