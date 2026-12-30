# Tipe Data Char

Data karakter/character (huruf), di Kotlin direpresentasikan oleh tipe `Char`. Untuk membuat data `Char`, di Kotlin kita bisa menggunakan tanda `'` (petik satu).

```kotlin
fun main() {
    var o: Char = 'O'
    var g: Char = 'G'
    var u: Char = 'U'
    var d: Char = 'D'

    print(o)
    print(g)
    print(u)
    print(d)
}
```

Output:

```text
OGUD
```

## Karakter Escape

Beberapa karakter ditulis dengan awalan `\`:

| Escape | Keterangan |
|---|---|
| `\n` | Baris baru |
| `\t` | Tab |
| `\'` | Petik satu |
| `\"` | Petik dua |
| `\\` | Garis miring terbalik |
| `\$` | Tanda dolar |

## Operasi pada Char

```kotlin
fun main() {
    val huruf: Char = 'a'

    println(huruf.uppercaseChar())
    println(huruf.isLetter())
    println(huruf.isDigit())
    println(huruf + 1)
    println(huruf.code)
    println('7'.digitToInt())
}
```

Output:

```text
A
true
false
b
97
7
```

`code` menghasilkan kode angka dari karakter tersebut, sedangkan `digitToInt()` mengubah karakter angka menjadi `Int`.

!!! warning "Char bukan String"
    `'A'` adalah `Char`, sedangkan `"A"` adalah `String`. Keduanya tipe data yang berbeda.
