# ReadWriteProperty Interface

Untuk properties `var`, gunakan `ReadWriteProperty<T, V>`. Selain `getValue()`, kita wajib membuat `setValue()`:

```kotlin
import kotlin.properties.ReadWriteProperty
import kotlin.reflect.KProperty

class Logged(private var value: String) : ReadWriteProperty<Any?, String> {
    override fun getValue(thisRef: Any?, property: KProperty<*>): String {
        println("Membaca ${property.name}: $value")
        return value
    }

    override fun setValue(thisRef: Any?, property: KProperty<*>, value: String) {
        println("Mengubah ${property.name}: ${this.value} -> $value")
        this.value = value
    }
}

class Villager(name: String) {
    var nickname: String by Logged(name)
}

fun main() {
    val villager = Villager("Sutinah")

    println(villager.nickname)
    villager.nickname = "Yu Tinah"
    println(villager.nickname)
}
```

Output:

```text
Membaca nickname: Sutinah
Sutinah
Mengubah nickname: Sutinah -> Yu Tinah
Membaca nickname: Yu Tinah
Yu Tinah
```

```mermaid
sequenceDiagram
    participant M as main
    participant V as Villager
    participant L as Logged
    M->>V: baca nickname
    V->>L: getValue()
    L-->>M: Sutinah
    M->>V: nickname = "Yu Tinah"
    V->>L: setValue("Yu Tinah")
```

Villager tidak menyimpan nilainya sendiri. Semua baca dan tulis diteruskan ke `Logged`.

`Logged` bisa dipakai oleh properties mana pun yang bertipe `String`, sehingga logika yang sama tidak perlu ditulis berulang di setiap [setter](../kotlin-oop/24-getter-setter.md).
