# Annotation Target

Satu baris `val name: String` di constructor Kotlin menghasilkan beberapa bagian di Java: parameter constructor, field, dan getter. Jika annotation dipasang di sana, bagian mana yang dimaksud?

Kita dapat menentukannya dengan `@target:NamaAnnotation`:

```kotlin
@Target(
    AnnotationTarget.VALUE_PARAMETER,
    AnnotationTarget.PROPERTY_GETTER,
    AnnotationTarget.FIELD
)
annotation class Marker

class Person(
    @param:Marker val firstName: String,
    @field:Marker val lastName: String,
    @get:Marker val nickname: String
)

fun main() {
    val type = Person::class.java

    println(type.constructors.first().parameters.map { it.isAnnotationPresent(Marker::class.java) })
    println(type.getDeclaredField("lastName").isAnnotationPresent(Marker::class.java))
    println(type.getMethod("getNickname").isAnnotationPresent(Marker::class.java))
}
```

Output:

```text
[true, false, false]
true
true
```

Baris pertama menunjukkan bahwa hanya parameter pertama yang memiliki `@Marker`.

## Daftar Target

| Target | Dipasang di |
|---|---|
| `@param:` | Parameter constructor |
| `@field:` | Field tempat nilai disimpan |
| `@get:` | Getter |
| `@set:` | Setter |
| `@setparam:` | Parameter setter |
| `@property:` | Properties Kotlin, tidak terlihat dari Java |
| `@file:` | Seluruh file, ditulis di baris paling atas |
| `@delegate:` | Object delegate, misalnya pada `by lazy` |
| `@receiver:` | Receiver dari extension function |

## Kapan Dibutuhkan?

Paling sering ketika memakai framework Java dari Kotlin. Misalnya, library validasi Java membaca annotation dari field, sehingga ditulis `@field:NotBlank val name: String`. Tanpa target yang tepat, annotation bisa terpasang di tempat yang tidak dibaca framework.
