# Abstract Properties & Function

Di dalam abstract class, properties dan function juga bisa dibuat `abstract`. Keduanya tidak memiliki isi, dan **wajib** di-override oleh child.

```kotlin
abstract class Animal {
    abstract val name: String
    abstract fun sound(): String

    fun introduce() {
        println("$name berbunyi ${sound()}")
    }
}

class Cat : Animal() {
    override val name: String = "Kucing Oren"
    override fun sound(): String = "meong minta makan"
}

class Rooster : Animal() {
    override val name: String = "Ayam Tetangga"
    override fun sound(): String = "kukuruyuk jam tiga pagi"
}

fun main() {
    val animals: List<Animal> = listOf(Cat(), Rooster())

    for (animal in animals) {
        animal.introduce()
    }
}
```

Output:

```text
Kucing Oren berbunyi meong minta makan
Ayam Tetangga berbunyi kukuruyuk jam tiga pagi
```

`introduce()` ditulis sekali di parent, sedangkan detailnya diisi oleh setiap child.

## Lupa Melakukan Override

```kotlin
abstract class Animal {
    abstract fun sound(): String
}

class Fish : Animal() // error: sound() belum dibuat
```

Inilah manfaat abstract: compiler mengingatkan jika ada bagian yang belum dibuat.

## `open` dan `abstract`

| | `open` | `abstract` |
|---|---|---|
| Memiliki isi di parent | Ya | Tidak |
| Wajib di-override | Tidak | Ya |
| Boleh di class biasa | Ya | Tidak, hanya di abstract class |
