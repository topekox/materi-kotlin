# Visibility Modifier

**Visibility modifier** menentukan dari mana sebuah class, function, atau properties boleh diakses.

| Modifier | Dapat diakses dari |
|---|---|
| `public` | Mana saja. Ini adalah default |
| `private` | Class itu sendiri, atau file itu sendiri jika ditulis di luar class |
| `protected` | Class itu sendiri dan child-nya |
| `internal` | Module yang sama |

```kotlin
open class Teacher(val name: String) {
    private val secret: String = "belum koreksi ujian"

    protected fun prepare() {
        println("$name menyiapkan soal kejutan")
    }

    fun confess() {
        println("$name $secret")
    }
}

class MathTeacher(name: String) : Teacher(name) {
    fun teach() {
        prepare()
        println("$name mengajar matematika")
    }
}

fun main() {
    val teacher = MathTeacher("Bu Ratna")
    teacher.teach()
    teacher.confess()
}
```

Output:

```text
Bu Ratna menyiapkan soal kejutan
Bu Ratna mengajar matematika
Bu Ratna belum koreksi ujian
```

- `prepare()` bisa dipanggil di `MathTeacher` karena `protected`, tetapi tidak dari `main()`.
- `secret` hanya terbaca di `Teacher`. `main()` hanya bisa melihatnya melalui `confess()`.

```kotlin
open class Teacher(val name: String) {
    private val secret: String = "belum koreksi ujian"
    protected fun prepare() = println("Menyiapkan soal")
}

fun main() {
    val teacher = Teacher("Bu Ratna")
    println(teacher.secret) // error: private
    teacher.prepare()       // error: protected
}
```

Pesan error compiler:

```text
error: cannot access 'val secret: String': it is private in '/Teacher'.
error: cannot access 'fun prepare(): Unit': it is protected in '/Teacher'.
```

## Constructor Private

Constructor juga bisa dibatasi. Kata kunci `constructor` wajib ditulis:

```kotlin
class Password private constructor(val value: String) {
    companion object {
        fun create(value: String): Password? =
            if (value.length >= 8) Password(value) else null
    }
}

fun main() {
    println(Password.create("cilok")?.value)
    println(Password.create("cilokpedas")?.value)
}
```

Output:

```text
null
cilokpedas
```

`companion object` dibahas di [Companion Object](36-companion-object.md).

!!! tip "Mulai dari yang paling tertutup"
    Pakai `private` lebih dulu, lalu longgarkan jika memang perlu. Menyembunyikan detail seperti ini disebut **encapsulation**, dan membuat isi class bisa diubah tanpa merusak kode lain.
