# Type Alias

**Type alias** memberikan nama lain untuk tipe data yang sudah ada. Tipe barunya tidak dibuat; hanya namanya yang berbeda.

```kotlin
typealias Score = Map<String, List<Int>>

fun average(scores: Score, name: String): Double =
    scores[name]?.average() ?: 0.0

fun main() {
    val scores: Score = mapOf(
        "Udin Cemilan" to listOf(70, 80),
        "Siti Kerupuk" to listOf(90, 95)
    )

    println(average(scores, "Siti Kerupuk"))
}
```

Output:

```text
92.5
```

## Type Alias untuk Function

Tipe function yang panjang menjadi lebih mudah dibaca:

```kotlin
typealias Greeting = (String) -> String

fun greet(name: String, greeting: Greeting) {
    println(greeting(name))
}

fun main() {
    greet("Mbah Sinyal") { "Sugeng enjing $it" }
    greet("Asep Kopling") { "Wilujeng enjing $it" }
}
```

Output:

```text
Sugeng enjing Mbah Sinyal
Wilujeng enjing Asep Kopling
```

## Mengatasi Nama yang Sama

Jika dua package memiliki class bernama sama, type alias dapat membedakannya:

```kotlin
import java.util.Date

typealias JavaDate = Date

data class Date(val day: Int, val month: String)

fun main() {
    val date = Date(17, "Agustus")
    val javaDate = JavaDate(0)

    println(date)
    println(javaDate.time)
}
```

Output:

```text
Date(day=17, month=Agustus)
0
```

Jika hanya dibutuhkan di satu file, `import ... as ...` juga bisa dipakai. Lihat [Package & Import](../kotlin-dasar/39-package-import.md).

!!! warning "Bukan tipe baru"
    Dengan `typealias UserId = String` dan `typealias Email = String`, keduanya tetap `String` dan bisa tertukar tanpa error. Untuk tipe yang benar-benar berbeda, gunakan [Inline Class](38-inline-class.md).
