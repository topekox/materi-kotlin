# Invariant

Secara default, parameter tipe bersifat **invariant**: tipe generic tidak bisa digantikan oleh tipe dengan parameter *child* maupun *parent*-nya.

`String` adalah child dari `Any`, tetapi `Box<String>` **bukan** child dari `Box<Any>`.

```kotlin
class Box<T>(var content: T)

fun main() {
    val text: Box<String> = Box("Jamu Beras Kencur")
    val anything: Box<Any> = text // error

    val other: Box<Any> = Box("Jamu")
    val textAgain: Box<String> = other // error
}
```

Pesan error compiler:

```text
error: initializer type mismatch: expected 'Box<Any>', actual 'Box<String>'.
error: initializer type mismatch: expected 'Box<String>', actual 'Box<Any>'.
```

## Mengapa Dilarang?

Andaikan baris `val anything: Box<Any> = text` diperbolehkan:

```kotlin
anything.content = 100            // sah, karena Int adalah Any
val value: String = text.content  // padahal isinya sekarang Int
```

`text` dan `anything` menunjuk object yang sama, sehingga `Box<String>` bisa berisi angka. Invariant mencegah hal ini.

```mermaid
flowchart LR
    S["String"] -->|"child dari"| A["Any"]
    BS["Box#lt;String#gt;"] x--x|"tidak berhubungan"| BA["Box#lt;Any#gt;"]
```

Walaupun `String` adalah child dari `Any`, kedua `Box` tidak saling menggantikan.

Ada dua pengecualian yang aman, dibahas di [Covariant](05-covariant.md) dan [Contravariant](06-contravariant.md).
