# Composition vs Inheritance

Ada dua cara utama memakai ulang kode di OOP:

- **Inheritance**: class mewarisi class lain. Hubungannya "**adalah**": kucing *adalah* hewan.
- **Composition**: class menyimpan object lain lalu memakai kemampuannya. Hubungannya "**punya**": motor *punya* mesin.

## Composition

```kotlin
class Engine(val cc: Int) {
    fun start() = println("Mesin $cc cc menyala")
}

class Motorcycle(private val engine: Engine) {
    fun ride() {
        engine.start()
        println("Motor berangkat")
    }
}

fun main() {
    Motorcycle(Engine(110)).ride()
}
```

Output:

```text
Mesin 110 cc menyala
Motor berangkat
```

`Motorcycle` bukan turunan `Engine`. Ia hanya menyimpan sebuah `Engine` dan memintanya bekerja.

## Ketika Inheritance Menjadi Masalah

Misalnya semua bebek diwariskan dari satu class:

```kotlin
open class Duck {
    open fun swim() = println("Berenang")
    open fun fly() = println("Terbang")
}

class RubberDuck : Duck() {
    override fun fly() {
        throw UnsupportedOperationException("Bebek karet tidak bisa terbang")
    }
}

fun main() {
    val ducks: List<Duck> = listOf(Duck(), RubberDuck())
    ducks.forEach { it.fly() } // RubberDuck membuat program berhenti
}
```

Output:

```text
Terbang
Exception in thread "main" java.lang.UnsupportedOperationException: Bebek karet tidak bisa terbang
```

`RubberDuck` terpaksa mewarisi `fly()` yang tidak cocok baginya. Kode ini lolos compiler, tetapi gagal saat dijalankan.

## Solusi dengan Composition

Jadikan cara terbang sebagai object terpisah yang **dimiliki** oleh bebek:

```kotlin
fun interface FlyBehavior {
    fun fly(): String
}

val withWings = FlyBehavior { "Terbang dengan sayap" }
val cannotFly = FlyBehavior { "Diam saja di bak mandi" }
val thrown = FlyBehavior { "Terbang karena dilempar adik" }

class Duck(val name: String, var flyBehavior: FlyBehavior) {
    fun fly() = println("$name: ${flyBehavior.fly()}")
}

fun main() {
    val wild = Duck("Bebek Sawah", withWings)
    val rubber = Duck("Bebek Karet", cannotFly)

    wild.fly()
    rubber.fly()

    rubber.flyBehavior = thrown
    rubber.fly()
}
```

Output:

```text
Bebek Sawah: Terbang dengan sayap
Bebek Karet: Diam saja di bak mandi
Bebek Karet: Terbang karena dilempar adik
```

- Perilaku baru cukup dibuat sebagai object baru, tanpa mengubah `Duck`.
- Perilaku bisa diganti saat program berjalan. Parent class tidak bisa diganti seperti ini.

```mermaid
classDiagram
    class Duck {
        +name String
        +flyBehavior FlyBehavior
        +fly()
    }
    class FlyBehavior {
        <<interface>>
        +fly() String
    }
    Duck o-- FlyBehavior : punya
```

## Composition dengan `by`

[Delegation](39-delegation.md) membuat composition lebih ringkas. Class dapat tersusun dari beberapa kemampuan sekaligus:

```kotlin
interface Swimmer {
    fun swim()
}

interface Singer {
    fun sing()
}

class PaddleSwimmer : Swimmer {
    override fun swim() = println("Mengayuh di kolam")
}

class OffKeySinger : Singer {
    override fun sing() = println("Kwek kwek fals")
}

class Duck : Swimmer by PaddleSwimmer(), Singer by OffKeySinger()

fun main() {
    val duck = Duck()
    duck.swim()
    duck.sing()
}
```

Output:

```text
Mengayuh di kolam
Kwek kwek fals
```

## Kapan Memakai yang Mana?

| | Inheritance | Composition |
|---|---|---|
| Hubungan | "adalah" | "punya" |
| Jumlah sumber | Satu parent class | Bebas |
| Diganti saat program berjalan | Tidak bisa | Bisa |
| Ketergantungan | Kuat: perubahan parent berdampak ke child | Lemah: cukup lewat function yang dipakai |

Pakai **inheritance** jika child benar-benar merupakan jenis dari parent, dan semua function parent masuk akal untuknya. Jika ragu, mulai dari **composition**.

!!! tip "Uji kalimatnya"
    Ucapkan "`B` adalah `A`". Jika janggal, misalnya "motor adalah mesin", gunakan composition.
