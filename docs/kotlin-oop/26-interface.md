# Interface

**Interface** adalah kontrak: daftar kemampuan yang harus dimiliki class yang memakainya. Interface tidak bisa dibuat menjadi object dan tidak memiliki constructor.

```kotlin
interface Flyable {
    val speed: Int
    fun fly()
}

class Bird(override val speed: Int) : Flyable {
    override fun fly() {
        println("Burung terbang $speed km/jam")
    }
}

class Slipper : Flyable {
    override val speed: Int = 80

    override fun fly() {
        println("Sandal emak terbang $speed km/jam")
    }
}

fun main() {
    val things: List<Flyable> = listOf(Bird(40), Slipper())
    things.forEach { it.fly() }
}
```

Output:

```text
Burung terbang 40 km/jam
Sandal emak terbang 80 km/jam
```

`Bird` dan `Slipper` tidak berhubungan sama sekali, tetapi sama-sama bisa terbang. Tanda `: Flyable` ditulis tanpa kurung karena interface tidak memiliki constructor.

## Function dengan Isi

Function di interface boleh memiliki isi. Function seperti ini tidak wajib di-override:

```kotlin
interface Greeter {
    val name: String

    fun sayHello(other: String) {
        println("Halo $other, saya $name")
    }
}

class Human(override val name: String) : Greeter

fun main() {
    Human("Neng Cilok").sayHello("Ujang Seblak")
}
```

Output:

```text
Halo Ujang Seblak, saya Neng Cilok
```

## Memakai Banyak Interface

Child hanya boleh memiliki satu parent class, tetapi boleh memakai banyak interface. Interface juga bisa mewarisi interface lain.

```kotlin
interface Greeter {
    val name: String
    fun sayHello() = println("Halo, saya $name")
}

interface Singer : Greeter {
    fun sing() = println("$name bernyanyi fals")
}

interface Cook {
    fun cook()
}

class Human(override val name: String) : Singer, Cook {
    override fun cook() = println("$name memasak air")
}

fun main() {
    val human = Human("Joko Sandal")
    human.sayHello()
    human.sing()
    human.cook()
}
```

Output:

```text
Halo, saya Joko Sandal
Joko Sandal bernyanyi fals
Joko Sandal memasak air
```

```mermaid
classDiagram
    class Greeter {
        <<interface>>
        +name String
        +sayHello()
    }
    class Singer {
        <<interface>>
        +sing()
    }
    class Cook {
        <<interface>>
        +cook()
    }
    Greeter <|-- Singer
    Singer <|.. Human
    Cook <|.. Human
```

## Konflik Nama Function

Jika dua interface memiliki function berisi dengan nama yang sama, class wajib melakukan override. Versi masing-masing interface dapat dipanggil dengan `super<NamaInterface>`:

```kotlin
interface Walker {
    fun move() = println("Jalan kaki")
}

interface Rider {
    fun move() = println("Naik ojek")
}

class Human : Walker, Rider {
    override fun move() {
        super<Walker>.move()
        super<Rider>.move()
    }
}

fun main() {
    Human().move()
}
```

Output:

```text
Jalan kaki
Naik ojek
```

## Interface atau Abstract Class?

| | Interface | Abstract class |
|---|---|---|
| Constructor | Tidak ada | Ada |
| Menyimpan data (`field`) | Tidak bisa | Bisa |
| Jumlah yang bisa dipakai | Banyak | Satu |
| Cocok untuk | Kemampuan, misalnya `Flyable` | Kelompok yang sejenis, misalnya `Animal` |
