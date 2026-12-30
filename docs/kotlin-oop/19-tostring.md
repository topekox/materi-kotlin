# toString() Function

`toString()` menghasilkan bentuk teks dari sebuah object. Function ini dipanggil otomatis ketika object dicetak dengan `println()` atau dimasukkan ke string template.

Bawaannya hanya berisi nama class dan kode, misalnya `User@1b6d3586`, sehingga tidak membantu. Kita dapat menggantinya dengan override:

```kotlin
class User(val username: String, val password: String) {
    override fun toString(): String = "User(username=$username)"
}

fun main() {
    val user = User("cak.wifi", "sinyalkuat")

    println(user)
    println("Login sebagai $user")
    println(user.toString().length)
}
```

Output:

```text
User(username=cak.wifi)
Login sebagai User(username=cak.wifi)
23
```

!!! danger "Jangan tampilkan data rahasia"
    Hasil `toString()` sering masuk ke log. Itulah sebabnya `password` tidak ikut ditulis pada contoh di atas.

Jika class hanya berisi data, [Data Class](30-data-class.md) membuatkan `toString()` secara otomatis.
