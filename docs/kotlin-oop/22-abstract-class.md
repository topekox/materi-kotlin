# Abstract Class

**Abstract class** adalah class yang tidak bisa dibuat menjadi object secara langsung. Class ini hanya berfungsi sebagai parent.

```kotlin
abstract class Location(val name: String) {
    fun printName() {
        println("Lokasi: $name")
    }
}

class City(name: String) : Location(name)
class Village(name: String) : Location(name)

fun main() {
    City("Kota Hujan Gorengan").printName()
    Village("Desa Sinyal Hilang").printName()
}
```

Output:

```text
Lokasi: Kota Hujan Gorengan
Lokasi: Desa Sinyal Hilang
```

"Lokasi" terlalu umum untuk dibuat object-nya. Yang nyata adalah kota atau desa, sehingga `Location` cocok dijadikan abstract.

```kotlin
abstract class Location(val name: String)

fun main() {
    val location = Location("Entah di mana") // error
}
```

Pesan error compiler:

```text
error: cannot create an instance of an abstract class.
```

!!! info "Tidak perlu `open`"
    Abstract class otomatis bisa diwariskan.
