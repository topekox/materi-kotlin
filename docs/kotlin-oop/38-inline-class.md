# Inline Class

Membungkus satu nilai ke dalam class membuat kode lebih aman, tetapi setiap object menambah pemakaian memory. **Inline class** memberikan keamanannya tanpa beban tersebut: compiler memakai nilai aslinya secara langsung jika memungkinkan.

```kotlin
@JvmInline
value class Email(val value: String) {
    init {
        require("@" in value) { "Email tidak valid: $value" }
    }

    fun domain(): String = value.substringAfter("@")
}

fun main() {
    val email = Email("neng.cilok@example.com")
    println(email.value)
    println(email.domain())

    try {
        Email("bukan-email")
    } catch (e: IllegalArgumentException) {
        println(e.message)
    }
}
```

Output:

```text
neng.cilok@example.com
example.com
Email tidak valid: bukan-email
```

!!! info "`inline class` dan `value class`"
    Di Kotlin versi lama, penulisannya adalah `inline class`. Sekarang gunakan `value class` dengan `@JvmInline`.

## Mencegah Data Tertukar

Dengan `String` biasa, urutan argument yang terbalik tidak terdeteksi. Dengan value class, compiler langsung menolaknya:

```kotlin
@JvmInline
value class Username(val value: String)

@JvmInline
value class Password(val value: String)

fun login(username: Username, password: Password) {
    println("Login ${username.value}")
}

fun main() {
    login(Password("pedas123"), Username("neng.cilok")) // error: tertukar
}
```

Pesan error compiler:

```text
error: argument type mismatch: actual type is 'Password', but 'Username' was expected.
error: argument type mismatch: actual type is 'Username', but 'Password' was expected.
```

## Aturan

- Primary constructor hanya memiliki satu properties, dan harus `val`.
- Boleh memiliki function dan memakai interface.
- Tidak bisa mewarisi class lain dan tidak bisa diwariskan.
