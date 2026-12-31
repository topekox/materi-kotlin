# Checking Existence

Memeriksa apakah data ada di collection.

```kotlin
fun main() {
    val members = setOf("Paijo", "Bejo", "Tumini")

    println("Bejo" in members)          // sama dengan contains()
    println(members.contains("Mukidi"))
    println(members.containsAll(listOf("Paijo", "Tumini")))
    println(members.isEmpty())
    println(members.isNotEmpty())
}
```

Output:

```text
true
false
true
false
true
```
