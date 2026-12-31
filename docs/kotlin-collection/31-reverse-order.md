# Reverse Order

- `reversed()` membuat **salinan** dengan urutan terbalik.
- `asReversed()` membuat **tampilan** terbalik yang ikut berubah jika data asli berubah.

```kotlin
fun main() {
    val source = mutableListOf("Paijo", "Bejo")
    val readOnly: List<String> = source

    val copy = readOnly.toList().reversed()
    val view = source.asReversed()

    source.add("Tumini")

    println(copy)
    println(view)
}
```

Output:

```text
[Bejo, Paijo]
[Tumini, Bejo, Paijo]
```

!!! info "`reversed()` pada MutableList di Java 21+"
    Java 21 menambahkan `reversed()` sendiri pada list, yang berupa tampilan, bukan salinan. Jika memang perlu salinan dari `MutableList`, panggil `toList().reversed()` agar hasilnya pasti.
