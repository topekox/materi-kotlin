# Operasi Perbandingan

Operator perbandingan (atau operator relasional) digunakan dalam Kotlin untuk membandingkan dua nilai dan menentukan hubungannya. Hasil dari setiap operasi perbandingan selalu berupa nilai Boolean, yaitu `true` (benar) atau `false` (salah).

| Operator | Keterangan |
|---|---|
| `>` | Lebih Dari |
| `<` | Kurang Dari |
| `>=` | Lebih Dari Sama Dengan |
| `<=` | Kurang Dari Sama Dengan |
| `==` | Sama Dengan |
| `!=` | Tidak Sama Dengan |

Contoh:

```kotlin
val a = 100
val b = 200

val result: Boolean = a > b
println(result)
println(a >= b)
println(a != b)
```

Output:

```text
false
false
true
```

## Membandingkan String

`==` pada String membandingkan isinya, dan huruf besar kecil dibedakan.

```kotlin
fun main() {
    println("Kotlin" == "Kotlin")
    println("Kotlin" == "kotlin")
    println("Kotlin".equals("kotlin", ignoreCase = true))
    println("Apel" < "Jeruk")
}
```

Output:

```text
true
false
true
true
```

`<` dan `>` pada String membandingkan urutan karakternya.

## `==` dan `===`

- `==` mengecek apakah **isinya** sama.
- `===` mengecek apakah keduanya **object yang sama**.

```kotlin
fun main() {
    val a = listOf(1, 2)
    val b = listOf(1, 2)
    val c = a

    println(a == b)
    println(a === b)
    println(a === c)
}
```

Output:

```text
true
false
true
```

Untuk kebutuhan sehari-hari, hampir selalu gunakan `==`.
