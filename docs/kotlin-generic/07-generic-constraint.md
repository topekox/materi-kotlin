# Generic Constraint

**Constraint** membatasi tipe apa saja yang boleh mengisi parameter tipe. Tulis batasnya setelah tanda `:`.

```kotlin
open class Villager(val name: String)
class Farmer(name: String) : Villager(name)

class Meeting<T : Villager>(val guest: T) {
    fun welcome() = println("Selamat datang, ${guest.name}")
}

fun main() {
    Meeting(Farmer("Paimin")).welcome()
    Meeting(Villager("Painem")).welcome()
}
```

Output:

```text
Selamat datang, Paimin
Selamat datang, Painem
```

`Meeting("Paimin")` ditolak karena `String` bukan turunan `Villager`. Berkat batasan itu, `guest.name` bisa langsung dipakai.

```mermaid
classDiagram
    class Villager {
        +name String
    }
    class Meeting~T~ {
        +guest T
        +welcome()
    }
    Villager <|-- Farmer
    Meeting ..> Villager : T harus turunan
```

`Meeting` hanya menerima `Villager` dan turunannya.

Tanpa constraint, batas default-nya adalah `Any?`, sehingga semua tipe, termasuk yang bisa `null`, diperbolehkan. Gunakan `<T : Any>` jika `null` tidak boleh.

## Kata Kunci `where`

Di dalam `< >` hanya bisa ditulis satu batas. Jika butuh lebih dari satu, gunakan `where`:

```kotlin
open class Villager(val name: String)

interface Cook {
    fun cook()
}

class Farmer(name: String) : Villager(name)

class Chef(name: String) : Villager(name), Cook {
    override fun cook() = println("$name memasak sayur lodeh")
}

class Kitchen<T>(val worker: T) where T : Villager, T : Cook {
    fun start() {
        println("${worker.name} masuk dapur")
        worker.cook()
    }
}

fun main() {
    Kitchen(Chef("Ngatiyem")).start()
    // Kitchen(Farmer("Paimin")) // error: Farmer bukan Cook
}
```

Output:

```text
Ngatiyem masuk dapur
Ngatiyem memasak sayur lodeh
```
