# Type Projection

Class yang memasukkan **dan** mengeluarkan `T` tidak bisa diberi `out` atau `in`. Akibatnya, function seperti ini sangat kaku:

```kotlin
class Box<T>(var content: T)

fun copy(from: Box<Any>, to: Box<Any>) {
    to.content = from.content
}

fun main() {
    val source = Box("Klepon") // Box<String>
    val target: Box<Any> = Box("Onde-onde")

    copy(source, target) // error: Box<String> bukan Box<Any>
}
```

Pesan error compiler:

```text
error: argument type mismatch: actual type is 'Box<String>', but 'Box<Any>' was expected.
```

**Type projection** menambahkan `out` atau `in` di tempat pemakaian, bukan di deklarasi class:

```kotlin
class Box<T>(var content: T)

fun copy(from: Box<out Any>, to: Box<in Any>) {
    to.content = from.content
}

fun main() {
    val source = Box("Klepon")
    val target: Box<Any> = Box("Onde-onde")

    copy(source, target)

    println(source.content)
    println(target.content)
}
```

Output:

```text
Klepon
Klepon
```

```mermaid
flowchart LR
    F["from: Box#lt;out Any#gt;<br/>hanya dibaca"] -->|"content"| C["copy()"]
    C -->|"content"| T["to: Box#lt;in Any#gt;<br/>hanya diisi"]
```

Data mengalir satu arah: keluar dari `from`, lalu masuk ke `to`.

## Batasan di Dalam Function

| Projection | Boleh | Tidak boleh |
|---|---|---|
| `Box<out Any>` | Membaca isi sebagai `Any` | Mengisi data |
| `Box<in Any>` | Mengisi dengan `Any` | Membaca isi sebagai `Any` (hanya sebagai `Any?`) |

```kotlin
class Box<T>(var content: T)

fun copy(from: Box<out Any>, to: Box<in Any>) {
    from.content = "Cenil"         // error: from hanya untuk dibaca
    val value: Any = to.content    // error: hasilnya Any?
}
```
