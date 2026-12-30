# Tipe Data Range

Dalam kasus tertentu membuat array yang berisi data yang angka berurutan. Membuat array dengan jumlah data sedikit mungkin mudah, tapi bagaimana jika data angka yang berurutannya sangat banyak, misal dari 1 sampai 1000, Kotlin mendukung tipe data range, yang digunakan untuk kebutuhan seperti ini. Cara membuat range di Kotlin sangat mudah cukup menggunakan tanda `..` (titik dua kali) :

```kotlin
val range = 1..100
```

## Operasi Range

| Operasi | Keterangan |
| --- | --- |
| `count()` | Mendapatkan total data di range |
| `contains(value)` | Mengecek apakah terdapat value tersebut |
| `first` | Mendapatkan nilai pertama |
| `last` | Mendapatkan nilai terakhir |
| `step` | Mendapatkan nilai tiap kenaikan |

Contoh:

```kotlin
val range = 1..100

println(range.count())
println(range.contains(50))
println(range.contains(500))
println(range.first)
println(range.last)
println(range.step)
```

Output:

```text
100
true
false
1
100
1
```

## Range Terbalik / Reverse

```kotlin
val rangeDown = 100 downTo 1
println(rangeDown.count())
println(rangeDown.contains(50))
println(rangeDown.contains(500))
println(rangeDown.first)
println(rangeDown.last)
println(rangeDown.step)
```

Output:

```text
100
true
false
100
1
-1
```

## Range dengan Step

```kotlin
val rangeStep = 1..100 step 5
println(rangeStep.count())
println(rangeStep.contains(50))
println(rangeStep.contains(500))
println(rangeStep.first)
println(rangeStep.last)
println(rangeStep.step)
```

Output:

```text
20
false
false
1
96
5
```

Perhatikan bahwa nilai terakhirnya `96`, bukan `100`, karena kenaikan `5` dari `1` tidak pernah tepat mengenai `100`.

## Range Tanpa Nilai Akhir

Tanda `..<` membuat range yang tidak mengikutsertakan nilai akhir. Ini berguna untuk index array.

```kotlin
fun main() {
    println((1..5).toList())
    println((1..<5).toList())
    println(('a'..'e').toList())
}
```

Output:

```text
[1, 2, 3, 4, 5]
[1, 2, 3, 4]
[a, b, c, d, e]
```

## Mengecek Nilai dengan `in`

```kotlin
fun main() {
    val umur = 25

    println(umur in 17..60)
    println(umur !in 17..60)
}
```

Output:

```text
true
false
```

!!! warning "Range menurun"
    `10..1` menghasilkan range kosong. Untuk urutan menurun gunakan `10 downTo 1`.
