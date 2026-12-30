# Inner Class

Class dapat ditulis di dalam class lain. Class yang di luar disebut **outer class**, dan yang di dalam disebut **nested class**.

## Nested Class

Secara default, nested class tidak bisa mengakses data outer class. Object-nya dibuat lewat nama outer class:

```kotlin
class Warung(val name: String) {
    class Menu(val food: String)
}

fun main() {
    val menu = Warung.Menu("Nasi Kucing")
    println(menu.food)
}
```

Output:

```text
Nasi Kucing
```

## Inner Class

Tambahkan `inner` agar class di dalam terhubung ke object outer-nya. Object inner class dibuat dari **object** outer class:

```kotlin
class Boss(val name: String) {
    inner class Employee(val name: String) {
        fun introduce() {
            println("Saya $name, bos saya ${this@Boss.name}")
        }
    }
}

fun main() {
    val boss1 = Boss("Juragan Cendol")
    val boss2 = Boss("Ratu Diskon")

    boss1.Employee("Paijo Rebahan").introduce()
    boss2.Employee("Asep Kopling").introduce()
}
```

Output:

```text
Saya Paijo Rebahan, bos saya Juragan Cendol
Saya Asep Kopling, bos saya Ratu Diskon
```

`name` milik `Employee` menutupi `name` milik `Boss`. Untuk mengakses milik outer class, tulis `this@Boss.name`.

## Perbandingan

| | Nested class | Inner class |
|---|---|---|
| Kata kunci | Tidak ada | `inner` |
| Akses data outer class | Tidak | Ya |
| Cara membuat | `Outer.Nested()` | `outer.Inner()` |

!!! tip "Utamakan nested class"
    Inner class terus menyimpan referensi ke outer class, sehingga outer class tidak bisa dibersihkan dari memory selama inner class masih dipakai. Pakai `inner` hanya jika memang membutuhkan data outer class.
