# Reflection

**Reflection** adalah kemampuan program untuk melihat strukturnya sendiri ketika berjalan: nama class, daftar properties, function, dan annotation-nya. Kemampuan ini banyak dipakai oleh framework.

## Mengambil Informasi Class

Gunakan `::class` pada nama class atau pada object:

```kotlin
class Person(val name: String)

fun main() {
    val person = Person("Tuti Galon")

    println(Person::class.simpleName)
    println(person::class == Person::class)
}
```

Output:

```text
Person
true
```

## Library Tambahan

Untuk membaca daftar properties dan function, tambahkan library `kotlin-reflect` di `build.gradle.kts`:

```kotlin
dependencies {
    implementation(kotlin("reflect"))
}
```

```kotlin
import kotlin.reflect.full.memberProperties

class Product(val name: String, val price: Int)

fun main() {
    val product = Product("Kerupuk Kaleng", 2_500)

    for (property in Product::class.memberProperties) {
        println("${property.name} = ${property.get(product)}")
    }
}
```

Output:

```text
name = Kerupuk Kaleng
price = 2500
```

## Contoh: Membuat Validasi Sendiri

Contoh berikut menggabungkan annotation, reflection, dan exception. `validate()` dapat memeriksa object dari class apa pun, selama properties-nya diberi `@NotBlank`:

```kotlin
import kotlin.reflect.full.findAnnotation
import kotlin.reflect.full.memberProperties

@Target(AnnotationTarget.PROPERTY)
annotation class NotBlank

class ValidationException(message: String) : Exception(message)

class CreateProductRequest(
    @NotBlank val id: String,
    @NotBlank val name: String,
    val note: String
)

fun validate(request: Any) {
    for (property in request::class.memberProperties) {
        if (property.findAnnotation<NotBlank>() == null) continue

        val value = property.getter.call(request)
        if (value is String && value.isBlank()) {
            throw ValidationException("${property.name} tidak boleh kosong")
        }
    }
}

fun main() {
    validate(CreateProductRequest("P1", "Kerupuk Kaleng", ""))
    println("Data pertama valid")

    try {
        validate(CreateProductRequest("P2", "", ""))
    } catch (e: ValidationException) {
        println(e.message)
    }
}
```

Output:

```text
Data pertama valid
name tidak boleh kosong
```

`note` boleh kosong karena tidak memiliki `@NotBlank`.

```mermaid
flowchart TD
    A[Ambil properties berikutnya] --> B{Ada @NotBlank?}
    B -->|Tidak| E{Masih ada properties?}
    B -->|Ya| C{Isinya kosong?}
    C -->|Ya| D[Lempar ValidationException]
    C -->|Tidak| E
    E -->|Ya| A
    E -->|Tidak| F[Data valid]
```

!!! warning "Gunakan seperlunya"
    Reflection lebih lambat daripada kode biasa, dan kesalahannya baru terlihat ketika program berjalan. Untuk aplikasi sehari-hari, jarang diperlukan.
