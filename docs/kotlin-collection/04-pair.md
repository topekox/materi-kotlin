# Pair

**Pair** adalah sepasang data. Pair banyak dipakai untuk membuat `Map`.

![Ilustrasi Pair: first dan second](../assets/images/collection/pair.svg)

```kotlin
fun main() {
    val first: Pair<String, Int> = Pair("Paijo", 25)
    val second = "Tukiyem" to 30 // bentuk singkat

    println(first.first)
    println(first.second)
    println(second)

    val (name, age) = second
    println("$name, $age tahun")
}
```

Output:

```text
Paijo
25
(Tukiyem, 30)
Tukiyem, 30 tahun
```

`to` adalah [infix function](../kotlin-dasar/28-infix-notation.md). Untuk tiga data tersedia `Triple`.
