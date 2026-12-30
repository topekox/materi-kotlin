# Properties di Constructor

Menulis parameter lalu menyalinnya ke properties terasa berulang. Tambahkan `val` atau `var` pada parameter primary constructor agar parameter tersebut langsung menjadi properties.

=== "Cara panjang"

    ```kotlin
    class User(paramUsername: String, paramPassword: String) {
        val username: String = paramUsername
        var password: String = paramPassword
    }
    ```

=== "Cara singkat"

    ```kotlin
    class User(val username: String, var password: String)
    ```

Kedua class di atas memiliki properties yang sama.

```kotlin
class User(val username: String, var password: String, val active: Boolean = true)

fun main() {
    val user = User("neng.cilok", "pedas123")
    user.password = "extraPedas456"

    println(user.username)
    println(user.password)
    println(user.active)
}
```

Output:

```text
neng.cilok
extraPedas456
true
```

## Ringkasan

| Penulisan | Hasil |
|---|---|
| `class User(name: String)` | Hanya parameter, tidak bisa diakses dari luar |
| `class User(val name: String)` | Properties yang tidak bisa diubah |
| `class User(var name: String)` | Properties yang bisa diubah |
