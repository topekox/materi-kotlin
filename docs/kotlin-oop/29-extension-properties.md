# Extension Properties

Selain function, kita bisa menambahkan properties ke class yang sudah ada. Properties ini wajib memakai getter:

```kotlin
class Student(val name: String)

val Student.upperName: String
    get() = name.uppercase()

val String.wordCount: Int
    get() = split(" ").size

fun main() {
    println(Student("Udin Cemilan").upperName)
    println("Makan cilok sambil hujan-hujanan".wordCount)
}
```

Output:

```text
UDIN CEMILAN
4
```

## Tidak Bisa Menyimpan Data

Extension properties tidak memiliki tempat penyimpanan (`field`), sehingga tidak boleh diberi nilai langsung:

```kotlin
class Student(val name: String)

val Student.school: String = "SMK Rebahan" // error
```

## Extension dengan Setter

Setter boleh dibuat selama nilainya disimpan ke properties yang memang ada:

```kotlin
class Temperature(var celsius: Double)

var Temperature.fahrenheit: Double
    get() = celsius * 9 / 5 + 32
    set(value) {
        celsius = (value - 32) * 5 / 9
    }

fun main() {
    val temperature = Temperature(100.0)
    println(temperature.fahrenheit)

    temperature.fahrenheit = 32.0
    println(temperature.celsius)
}
```

Output:

```text
212.0
0.0
```

!!! tip "Function atau properties?"
    Gunakan extension properties untuk nilai yang ringan dihitung. Jika prosesnya berat atau membutuhkan parameter, gunakan extension function.
