# Getter dan Setter

Setiap properties memiliki **getter** untuk mengambil nilai dan **setter** untuk mengubah nilai. Kotlin membuatkan keduanya secara otomatis, tetapi kita bisa menulisnya sendiri jika butuh aturan tambahan.

## Setter

Kata kunci `field` menunjuk ke tempat penyimpanan nilai properties tersebut:

```kotlin
class Note(title: String) {
    var title: String = title
        set(value) {
            if (value.isBlank()) {
                println("Judul tidak boleh kosong")
            } else {
                field = value
            }
        }
}

fun main() {
    val note = Note("Utang Warung")
    note.title = ""
    println(note.title)

    note.title = "Utang Warung Lunas"
    println(note.title)
}
```

Output:

```text
Judul tidak boleh kosong
Utang Warung
Utang Warung Lunas
```

Cara memakainya tidak berubah: tetap `note.title = ...`, dan setter dijalankan di balik layar.

!!! warning "Jangan menulis `title = value` di dalam setter"
    Kode itu memanggil setter lagi tanpa henti dan berakhir dengan `StackOverflowError`. Gunakan `field = value`.

## Getter

Getter berguna untuk properties yang nilainya dihitung dari data lain:

```kotlin
class Rectangle(var width: Int, var height: Int) {
    val area: Int
        get() = width * height
}

fun main() {
    val rectangle = Rectangle(4, 5)
    println(rectangle.area)

    rectangle.width = 10
    println(rectangle.area)
}
```

Output:

```text
20
50
```

`area` tidak menyimpan nilai. Getter dihitung ulang setiap kali diakses, sehingga hasilnya selalu sesuai.

## Setter Private

Agar properties hanya bisa diubah dari dalam class:

```kotlin
class Wallet {
    var balance: Int = 0
        private set

    fun deposit(amount: Int) {
        balance += amount
    }
}

fun main() {
    val wallet = Wallet()
    wallet.deposit(15_000)
    println(wallet.balance)
}
```

Output:

```text
15000
```

Menulis `wallet.balance = 999_999` dari luar class menghasilkan error.
