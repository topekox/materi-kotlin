# Latihan

Kerjakan sendiri terlebih dahulu, lalu buka jawabannya untuk membandingkan. Jawaban Anda boleh berbeda selama hasilnya sama.

## 1. Celengan

Buat class `PiggyBank` dengan properties `owner` dan `balance`. `balance` hanya boleh diubah melalui function `save(amount)` dan `smash()`. `smash()` mengembalikan seluruh isi celengan dan mengosongkannya.

Materi: constructor, function, visibility modifier.

??? example "Jawaban"

    ```kotlin
    class PiggyBank(val owner: String) {
        var balance: Int = 0
            private set

        fun save(amount: Int) {
            require(amount > 0) { "Jumlah harus lebih dari 0" }
            balance += amount
        }

        fun smash(): Int {
            val total = balance
            balance = 0
            return total
        }
    }

    fun main() {
        val bank = PiggyBank("Siti Kerupuk")
        bank.save(5_000)
        bank.save(10_000)

        println("${bank.owner} mendapat ${bank.smash()}")
        println("Sisa ${bank.balance}")
    }
    ```

    Output:

    ```text
    Siti Kerupuk mendapat 15000
    Sisa 0
    ```

## 2. Luas Bangun Datar

Buat abstract class `Shape` dengan function abstract `area()`. Buat child `Square` dan `Triangle`, lalu tampilkan luas semuanya dari satu `List<Shape>`.

Materi: abstract class, overriding, polymorphism.

??? example "Jawaban"

    ```kotlin
    abstract class Shape(val name: String) {
        abstract fun area(): Double
    }

    class Square(private val side: Double) : Shape("Persegi") {
        override fun area(): Double = side * side
    }

    class Triangle(private val base: Double, private val height: Double) : Shape("Segitiga") {
        override fun area(): Double = base * height / 2
    }

    fun main() {
        val shapes: List<Shape> = listOf(Square(4.0), Triangle(6.0, 5.0))
        shapes.forEach { println("${it.name}: ${it.area()}") }
    }
    ```

    Output:

    ```text
    Persegi: 16.0
    Segitiga: 15.0
    ```

## 3. Keranjang Belanja

Buat data class `Item` berisi nama, harga, dan jumlah. Buat class `Cart` yang bisa ditambah dengan operator `+=` dan memiliki properties `total` yang dihitung otomatis.

Materi: data class, getter, operator overloading.

??? example "Jawaban"

    ```kotlin
    data class Item(val name: String, val price: Int, val quantity: Int)

    class Cart {
        private val items = mutableListOf<Item>()

        val total: Int
            get() = items.sumOf { it.price * it.quantity }

        operator fun plusAssign(item: Item) {
            items.add(item)
        }
    }

    fun main() {
        val cart = Cart()
        cart += Item("Cilok", 1_000, 10)
        cart += Item("Es Teh", 4_000, 2)

        println("Total: ${cart.total}")
    }
    ```

    Output:

    ```text
    Total: 18000
    ```

## 4. Status Ojek

Buat sealed class `Ride` dengan tiga kemungkinan: mencari pengemudi, dijemput (berisi nama pengemudi dan menit), dan dibatalkan (berisi alasan). Buat function yang mengubahnya menjadi teks.

Materi: sealed class, `when`, smart cast.

??? example "Jawaban"

    ```kotlin
    sealed class Ride {
        data object Searching : Ride()
        data class OnTheWay(val driver: String, val minutes: Int) : Ride()
        data class Cancelled(val reason: String) : Ride()
    }

    fun describe(ride: Ride): String = when (ride) {
        Ride.Searching -> "Mencari pengemudi"
        is Ride.OnTheWay -> "${ride.driver} tiba dalam ${ride.minutes} menit"
        is Ride.Cancelled -> "Dibatalkan: ${ride.reason}"
    }

    fun main() {
        println(describe(Ride.Searching))
        println(describe(Ride.OnTheWay("Asep Kopling", 5)))
        println(describe(Ride.Cancelled("rantai putus")))
    }
    ```

    Output:

    ```text
    Mencari pengemudi
    Asep Kopling tiba dalam 5 menit
    Dibatalkan: rantai putus
    ```

## 5. Pendaftaran Kucing

Buat class `CatRegistry` yang menolak nama kosong dan nama yang sudah terdaftar dengan exception buatan sendiri.

Materi: exception, collection, `throw`.

??? example "Jawaban"

    ```kotlin
    class RegistrationException(message: String) : Exception(message)

    class CatRegistry {
        private val names = mutableSetOf<String>()

        fun register(name: String) {
            if (name.isBlank()) throw RegistrationException("Nama kucing kosong")
            if (!names.add(name)) throw RegistrationException("$name sudah terdaftar")
            println("$name berhasil didaftarkan")
        }
    }

    fun main() {
        val registry = CatRegistry()

        for (name in listOf("Oren Barbar", "", "Oren Barbar", "Mochi Galak")) {
            try {
                registry.register(name)
            } catch (e: RegistrationException) {
                println("Gagal: ${e.message}")
            }
        }
    }
    ```

    Output:

    ```text
    Oren Barbar berhasil didaftarkan
    Gagal: Nama kucing kosong
    Gagal: Oren Barbar sudah terdaftar
    Mochi Galak berhasil didaftarkan
    ```
