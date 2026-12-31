# ReadOnlyProperty Interface

Pada bab OOP kita memakai delegate bawaan seperti [`lazy`](../kotlin-oop/40-lazy-properties.md). Kita juga bisa membuat delegate sendiri. Untuk properties `val`, gunakan generic interface `ReadOnlyProperty<T, V>`:

- `T` adalah tipe object pemilik properties.
- `V` adalah tipe nilai properties.

```kotlin
import kotlin.properties.ReadOnlyProperty
import kotlin.reflect.KProperty

class LoudName(private val value: String) : ReadOnlyProperty<Any?, String> {
    private var counter = 0

    override fun getValue(thisRef: Any?, property: KProperty<*>): String {
        counter++
        println("Properties ${property.name} dibaca")
        return "$counter. ${value.uppercase()}"
    }
}

class Villager(name: String) {
    val name: String by LoudName(name)
}

fun main() {
    val villager = Villager("Tukiyem")

    println(villager.name)
    println(villager.name)
}
```

Output:

```text
Properties name dibaca
1. TUKIYEM
Properties name dibaca
2. TUKIYEM
```

Setiap kali `name` dibaca, Kotlin memanggil `getValue()`. Di situ kita bisa mencatat, mengubah, atau menghitung nilainya.
