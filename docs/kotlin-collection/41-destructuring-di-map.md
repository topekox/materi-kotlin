# Destructuring Declaration di Map

Setiap entry `Map` memiliki `component1()` (key) dan `component2()` (value), sehingga bisa memakai [destructuring](../kotlin-oop/42-destructuring.md).

```kotlin
fun main() {
    val jobs = mapOf("Paijo" to "Cukur", "Bejo" to "Lele")

    for ((name, job) in jobs) {
        println("$name: $job")
    }

    jobs.forEach { (name, _) -> println("Halo $name") }
}
```

Output:

```text
Paijo: Cukur
Bejo: Lele
Halo Paijo
Halo Bejo
```
