# Inheritance

**Inheritance** atau pewarisan memungkinkan sebuah class mewarisi properties dan function dari class lain. Class yang mewariskan disebut **parent**, dan yang mewarisi disebut **child**.

Aturan di Kotlin:

- Class secara default bersifat `final`, artinya tidak bisa diwariskan. Tambahkan `open` agar bisa.
- Satu child hanya boleh memiliki satu parent class.
- Satu parent boleh memiliki banyak child.

```kotlin
open class Employee(val name: String) {
    fun sayHello(name: String) {
        println("Halo $name, saya ${this.name}")
    }
}

class Manager(name: String) : Employee(name) {
    fun holdMeeting() {
        println("$name memulai rapat yang seharusnya cukup lewat chat")
    }
}

class OfficeBoy(name: String) : Employee(name)

fun main() {
    val manager = Manager("Mbah Sinyal")
    manager.sayHello("Cak Wifi")
    manager.holdMeeting()

    val officeBoy = OfficeBoy("Cak Wifi")
    officeBoy.sayHello("Mbah Sinyal")
}
```

Output:

```text
Halo Cak Wifi, saya Mbah Sinyal
Mbah Sinyal memulai rapat yang seharusnya cukup lewat chat
Halo Mbah Sinyal, saya Cak Wifi
```

`Manager` dan `OfficeBoy` tidak menulis `sayHello()`, tetapi tetap memilikinya karena mewarisinya dari `Employee`.

```mermaid
classDiagram
    class Employee {
        +String name
        +sayHello(name)
    }
    class Manager {
        +holdMeeting()
    }
    Employee <|-- Manager
    Employee <|-- OfficeBoy
```

## Memanggil Constructor Parent

Tanda `: Employee(name)` memanggil constructor parent. Jika parent membutuhkan parameter, child wajib mengisinya.

Perhatikan bahwa parameter di `Manager(name: String)` ditulis tanpa `val`, karena properties `name` sudah dimiliki `Employee`.

## Tanpa `open`

```kotlin
class Employee(val name: String)

class Manager(name: String) : Employee(name) // error: Employee bersifat final
```

!!! tip "Kapan memakai inheritance?"
    Gunakan jika hubungannya masuk akal dibaca sebagai "adalah": Manager **adalah** Employee. Jika hubungannya "memiliki", simpan saja sebagai properties. Mobil **memiliki** mesin, bukan mobil adalah mesin.
