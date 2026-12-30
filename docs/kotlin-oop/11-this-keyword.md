# this Keyword

`this` menunjuk ke object yang sedang menjalankan kode tersebut. Kata kunci ini paling sering dipakai ketika nama parameter sama dengan nama properties.

## Masalah Tanpa `this`

Parameter `name` menutupi properties `name`, sehingga yang tampil justru nama yang disapa:

```kotlin
class Person(val name: String) {
    fun sayHello(name: String) {
        println("Halo $name, saya $name")
    }
}

fun main() {
    Person("Asep Kopling").sayHello("Neng Cilok")
}
```

Output:

```text
Halo Neng Cilok, saya Neng Cilok
```

Kondisi ini disebut *shadowing*.

## Menggunakan `this`

```kotlin
class Person(val name: String) {
    fun sayHello(name: String) {
        println("Halo $name, saya ${this.name}")
    }
}

fun main() {
    Person("Asep Kopling").sayHello("Neng Cilok")
}
```

Output:

```text
Halo Neng Cilok, saya Asep Kopling
```

`name` adalah parameter, sedangkan `this.name` adalah properties milik object.

## Mengembalikan `this`

Function dapat mengembalikan object-nya sendiri agar pemanggilannya bisa disambung:

```kotlin
class Order(val customer: String) {
    val items = mutableListOf<String>()

    fun add(item: String): Order {
        items.add(item)
        return this
    }
}

fun main() {
    val order = Order("Asep Kopling").add("Bakso").add("Es Teh")
    println("${order.customer}: ${order.items}")
}
```

Output:

```text
Asep Kopling: [Bakso, Es Teh]
```

Jika tidak ada nama yang bentrok, `this.` boleh tidak ditulis.
