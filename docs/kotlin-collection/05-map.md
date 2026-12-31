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

## Membaca Isi Map

```kotlin
fun main() {
    val goats = mapOf("Paijo" to 2, "Bejo" to 5)

    println(goats.keys)
    println(goats.values)
    println(goats.entries)
    println(goats.containsKey("Paijo"))
    println(goats.containsValue(10))
}
```

Output:

```text
[Paijo, Bejo]
[2, 5]
[Paijo=2, Bejo=5]
true
false
```

## Menambah Banyak Data Sekaligus

- `putAll()` memasukkan semua isi map lain.
- `getOrPut()` mengambil value. Jika key belum ada, value dari lambda disimpan lebih dulu.

```kotlin
fun main() {
    val goats = mutableMapOf("Paijo" to 2)

    goats.putAll(mapOf("Bejo" to 5, "Tumini" to 1))
    println(goats)

    println(goats.getOrPut("Paijo") { 100 })
    println(goats.getOrPut("Mukidi") { 3 })
    println(goats)
}
```

Output:

```text
{Paijo=2, Bejo=5, Tumini=1}
2
3
{Paijo=2, Bejo=5, Tumini=1, Mukidi=3}
```
