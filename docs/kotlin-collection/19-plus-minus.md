# Plus & Minus Operators

Operator `+` dan `-` menghasilkan collection **baru**. Sisi kanannya boleh satu data atau collection.

```kotlin
fun main() {
    val team = listOf("Paijo", "Bejo", "Tumini")

    println(team + "Painem")
    println(team + listOf("Mukidi", "Jumari"))
    println(team - "Bejo")
    println(team - listOf("Paijo", "Tumini"))
    println(team)
}
```

Output:

```text
[Paijo, Bejo, Tumini, Painem]
[Paijo, Bejo, Tumini, Mukidi, Jumari]
[Paijo, Tumini]
[Bejo]
[Paijo, Bejo, Tumini]
```

## Pada Map

Yang dikurangi adalah **key**:

```kotlin
fun main() {
    val goats = mapOf("Paijo" to 2, "Bejo" to 5)

    println(goats + ("Tumini" to 1))
    println(goats - "Paijo")
}
```

Output:

```text
{Paijo=2, Bejo=5, Tumini=1}
{Bejo=5}
```
