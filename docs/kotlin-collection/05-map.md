# Map

**Map** menyimpan pasangan **key** dan **value**. Key harus unik. Key yang sama akan menimpa value lama.

```kotlin
fun main() {
    val jobs = mapOf(
        "Paijo" to "Tukang cukur",
        "Mukidi" to "Peternak lele",
        "Paijo" to "Juragan cukur",
    )

    println(jobs.size)
    println(jobs["Paijo"])
    println(jobs["Bejo"])

    for ((name, job) in jobs) {
        println("$name: $job")
    }
}
```

Output:

```text
2
Juragan cukur
null
Paijo: Juragan cukur
Mukidi: Peternak lele
```

![Ilustrasi Map: pasangan key dan value](../assets/images/collection/map.svg)

## MutableMap

```kotlin
fun main() {
    val debts = mutableMapOf<String, Int>()

    debts["Bejo"] = 5_000
    debts.put("Tumini", 12_000)
    debts["Bejo"] = 7_000
    println(debts)
    println(debts.getOrDefault("Jumari", 0))

    debts.remove("Tumini")
    println(debts)
}
```

Output:

```text
{Bejo=7000, Tumini=12000}
0
{Bejo=7000}
```
