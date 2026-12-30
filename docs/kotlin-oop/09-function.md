# Function di Class

Function yang ditulis di dalam class menjadi perilaku setiap object dari class tersebut. Function ini dapat memakai properties object-nya secara langsung.

```kotlin
class Person(val firstName: String, val lastName: String) {

    fun sayHello(name: String) {
        println("Halo $name, saya $firstName")
    }

    fun getFullName(): String = "$firstName $lastName"
}

fun main() {
    val bambang = Person("Bambang", "Gorengan")
    val siti = Person("Siti", "Kerupuk")

    bambang.sayHello("Joko Sandal")
    siti.sayHello("Joko Sandal")
    println(siti.getFullName())
}
```

Output:

```text
Halo Joko Sandal, saya Bambang
Halo Joko Sandal, saya Siti
Siti Kerupuk
```

Function-nya sama, tetapi hasilnya berbeda karena data setiap object berbeda.

## Function yang Mengubah Properties

```kotlin
class Wallet(val owner: String) {
    var balance: Int = 0

    fun deposit(amount: Int) {
        balance += amount
        println("$owner menabung $amount, saldo $balance")
    }

    fun spend(amount: Int) {
        if (amount > balance) {
            println("$owner gagal belanja, saldo hanya $balance")
            return
        }
        balance -= amount
        println("$owner belanja $amount, saldo $balance")
    }
}

fun main() {
    val wallet = Wallet("Paijo Rebahan")
    wallet.deposit(50_000)
    wallet.spend(20_000)
    wallet.spend(100_000)
}
```

Output:

```text
Paijo Rebahan menabung 50000, saldo 50000
Paijo Rebahan belanja 20000, saldo 30000
Paijo Rebahan gagal belanja, saldo hanya 30000
```

Aturan "belanja tidak boleh melebihi saldo" berada di dalam `Wallet`, sehingga tidak perlu ditulis ulang di setiap tempat yang memakainya.
