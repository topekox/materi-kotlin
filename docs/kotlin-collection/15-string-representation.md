# String Representation

`joinToString` mengubah collection menjadi satu String dengan pemisah, awalan, dan akhiran.

```kotlin
fun main() {
    val names = listOf("Paijo", "Bejo", "Tumini")

    println(names.joinToString())
    println(names.joinToString(separator = " | ", prefix = "[", postfix = "]"))
    println(names.joinToString(" & ") { it.uppercase() })
    println(names.joinToString(limit = 2, truncated = "dan lain-lain"))
}
```

Output:

```text
Paijo, Bejo, Tumini
[Paijo | Bejo | Tumini]
PAIJO & BEJO & TUMINI
Paijo, Bejo, dan lain-lain
```

## joinTo

`joinTo` menambahkan hasilnya ke `Appendable`, misalnya `StringBuilder`:

```kotlin
fun main() {
    val text = StringBuilder("Peserta ronda: ")
    listOf("Paijo", "Bejo").joinTo(text, " dan ")

    println(text)
}
```

Output:

```text
Peserta ronda: Paijo dan Bejo
```
