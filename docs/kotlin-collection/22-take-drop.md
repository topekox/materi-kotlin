# Take & Drop

`take` **mengambil** sejumlah data, sedangkan `drop` **membuang** sejumlah data lalu mengambil sisanya.

| Ambil | Buang | Arah |
|---|---|---|
| `take(n)` | `drop(n)` | Dari awal |
| `takeLast(n)` | `dropLast(n)` | Dari akhir |
| `takeWhile { }` | `dropWhile { }` | Dari awal, selama `true` |
| `takeLastWhile { }` | `dropLastWhile { }` | Dari akhir, selama `true` |

```kotlin
fun main() {
    val numbers = listOf(1, 2, 3, 4, 1)

    println(numbers.take(2))
    println(numbers.takeLast(2))
    println(numbers.takeWhile { it < 3 })
    println(numbers.takeLastWhile { it < 3 })
    println(numbers.drop(2))
    println(numbers.dropLast(2))
    println(numbers.dropWhile { it < 3 })
    println(numbers.dropLastWhile { it < 3 })
}
```

Output:

```text
[1, 2]
[4, 1]
[1, 2]
[1]
[3, 4, 1]
[1, 2, 3]
[3, 4, 1]
[1, 2, 3, 4]
```

`takeWhile` berhenti pada data pertama yang tidak cocok, meskipun sesudahnya ada yang cocok.
