# ObservableProperty Class

Dengan `ReadWriteProperty`, kita harus menyimpan nilainya sendiri. Jika hanya ingin melakukan sesuatu **sebelum** dan **sesudah** nilai berubah, turunkan class generic `ObservableProperty<V>`:

```kotlin
import kotlin.properties.ObservableProperty
import kotlin.reflect.KProperty

class Tracked<T>(initial: T) : ObservableProperty<T>(initial) {
    override fun beforeChange(property: KProperty<*>, oldValue: T, newValue: T): Boolean {
        println("Akan mengubah ${property.name}: $oldValue -> $newValue")
        return true
    }

    override fun afterChange(property: KProperty<*>, oldValue: T, newValue: T) {
        println("Selesai mengubah ${property.name}")
    }
}

class Cow {
    var owner: String by Tracked("Mbah Karyo")
    var weight: Int by Tracked(200)
}

fun main() {
    val cow = Cow()
    cow.owner = "Marsudi"
    cow.weight = 250

    println("${cow.owner}, ${cow.weight} kg")
}
```

Output:

```text
Akan mengubah owner: Mbah Karyo -> Marsudi
Selesai mengubah owner
Akan mengubah weight: 200 -> 250
Selesai mengubah weight
Marsudi, 250 kg
```

Jika `beforeChange()` mengembalikan `false`, perubahan dibatalkan.

## Delegate Siap Pakai di `Delegates`

| Function | Kegunaan |
|---|---|
| `Delegates.observable(value) { }` | Dipanggil setelah nilai berubah |
| `Delegates.vetoable(value) { }` | Dipanggil sebelum berubah dan bisa menolak |
| `Delegates.notNull<T>()` | Properties diisi belakangan; error jika dibaca sebelum diisi |

`observable` dan `vetoable` sudah dibahas di [Observable Properties](../kotlin-oop/41-observable-properties.md). `notNull` berguna untuk tipe seperti `Int`, yang tidak bisa memakai [`lateinit`](../kotlin-oop/25-lateinit.md):

```kotlin
import kotlin.properties.Delegates

class Cow {
    var age: Int by Delegates.notNull<Int>()
}

fun main() {
    val cow = Cow()

    try {
        println(cow.age)
    } catch (e: IllegalStateException) {
        println("Umur belum diisi")
    }

    cow.age = 3
    println(cow.age)
}
```

Output:

```text
Umur belum diisi
3
```
