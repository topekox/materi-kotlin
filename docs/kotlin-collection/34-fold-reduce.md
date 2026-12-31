# Fold & Reduce

`reduce` dan `fold` menggabungkan data satu per satu. Hasil satu langkah dipakai di langkah berikutnya.

- `reduce` memakai **data pertama** sebagai nilai awal.
- `fold` memakai **nilai awal yang kita tentukan**, dan tipenya boleh berbeda.

```mermaid
flowchart LR
    I["awal: 0"] -->|"+ 10"| A["10"] -->|"+ 40"| B["50"] -->|"+ 30"| C["80"]
```

```kotlin
fun main() {
    val numbers = listOf(10, 40, 30)

    println(numbers.reduce { total, value -> total + value })
    println(numbers.fold(0) { total, value -> total + value })
    println(numbers.fold("Panen:") { text, value -> "$text $value" })
    println(numbers.foldRight("") { value, text -> "$text$value;" })
    println(numbers.foldIndexed(0) { index, total, value -> total + index * value })
}
```

Output:

```text
80
80
Panen: 10 40 30
30;40;10;
100
```

`reduceRight` dan `foldRight` berjalan dari belakang. Perhatikan urutan parameter lambdanya terbalik. `reduce` pada collection kosong melempar exception.

## Varian dengan Index

| Function | Arah | Nilai awal |
|---|---|---|
| `reduceIndexed` | Dari depan | Data pertama |
| `foldIndexed` | Dari depan | Ditentukan |
| `reduceRightIndexed` | Dari belakang | Data terakhir |
| `foldRightIndexed` | Dari belakang | Ditentukan |

```kotlin
fun main() {
    val numbers = listOf(1, 2, 3)

    println(numbers.reduceIndexed { index, total, value -> total + index * value })
    println(numbers.reduceRightIndexed { index, value, total -> total + index * value })
    println(numbers.foldRightIndexed("") { index, value, text -> "$text($index=$value)" })
}
```

Output:

```text
9
5
(2=3)(1=2)(0=1)
```
