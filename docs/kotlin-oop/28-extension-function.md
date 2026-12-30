# Extension Function

[Extension function](../kotlin-dasar/27-extension-function.md) juga dapat dibuat untuk class buatan sendiri. Ini berguna untuk menambah kemampuan tanpa mengubah class aslinya.

```kotlin
class Student(val name: String, val age: Int)

fun Student.sayHello(other: String) {
    println("Halo $other, saya $name, umur $age")
}

fun main() {
    Student("Udin Cemilan", 15).sayHello("Tuti Galon")
}
```

Output:

```text
Halo Tuti Galon, saya Udin Cemilan, umur 15
```

## Tidak Bisa Mengakses Data Private

Extension function sebenarnya function biasa di luar class. Karena itu, `private` dan `protected` tetap tidak terbaca:

```kotlin
class Student(val name: String, private val score: Int)

fun Student.printScore() {
    println("$name mendapat $score") // error: score bersifat private
}
```

## Function Asli Selalu Diutamakan

Jika class sudah memiliki function dengan nama dan parameter yang sama, extension function diabaikan:

```kotlin
class Student(val name: String) {
    fun greet() = println("Asli: saya $name")
}

fun Student.greet() = println("Extension: saya $name")

fun main() {
    Student("Udin Cemilan").greet()
}
```

Output:

```text
Asli: saya Udin Cemilan
```

## Nullable Extension Function

Tambahkan `?` pada tipe agar function dapat dipanggil pada data yang `null`:

```kotlin
class Student(val name: String)

fun Student?.nameOrDefault(): String = this?.name ?: "Siswa Gaib"

fun main() {
    val student1: Student? = Student("Udin Cemilan")
    val student2: Student? = null

    println(student1.nameOrDefault())
    println(student2.nameOrDefault())
}
```

Output:

```text
Udin Cemilan
Siswa Gaib
```
