# hashCode() Function

`hashCode()` menghasilkan angka `Int` yang mewakili sebuah object. Collection seperti `HashSet` dan `HashMap` memakainya untuk menemukan data dengan cepat.

## Aturan Penting

1. Dua object yang sama menurut `equals()` **wajib** memiliki `hashCode()` yang sama.
2. Dua object dengan `hashCode()` sama **belum tentu** sama. Kepastiannya tetap ditentukan `equals()`.

Aturan kedua dapat dibuktikan dengan dua teks berikut:

```kotlin
fun main() {
    println("Aa".hashCode())
    println("BB".hashCode())
    println("Aa" == "BB")
}
```

Output:

```text
2112
2112
false
```

## Cara Kerja di `HashSet`

```mermaid
flowchart TD
    A[Tambah data baru] --> B{hashCode sudah ada?}
    B -->|Tidak| C[Data disimpan]
    B -->|Ya| D{equals bernilai true?}
    D -->|Tidak| C
    D -->|Ya| E[Dianggap duplikat, tidak disimpan]
```

## Jika `hashCode()` Lupa Ditulis

Pada contoh ini, `equals()` ada tetapi `hashCode()` tidak:

```kotlin
class BadCompany(val name: String) {
    override fun equals(other: Any?): Boolean = other is BadCompany && other.name == name
}

class GoodCompany(val name: String) {
    override fun equals(other: Any?): Boolean = other is GoodCompany && other.name == name
    override fun hashCode(): Int = name.hashCode()
}

fun main() {
    val bad = setOf(BadCompany("PT Cilok"), BadCompany("PT Cilok"))
    val good = setOf(GoodCompany("PT Cilok"), GoodCompany("PT Cilok"))

    println("Tanpa hashCode: ${bad.size} data")
    println("Dengan hashCode: ${good.size} data")
}
```

Output:

```text
Tanpa hashCode: 2 data
Dengan hashCode: 1 data
```

Tanpa `hashCode()`, `Set` gagal mengenali data yang sama.

## Beberapa Properties

Jika pembandingnya lebih dari satu properties, gabungkan dengan `Objects.hash`:

```kotlin
import java.util.Objects

class Address(val street: String, val city: String) {
    override fun equals(other: Any?): Boolean =
        other is Address && other.street == street && other.city == city

    override fun hashCode(): Int = Objects.hash(street, city)
}

fun main() {
    val a = Address("Jl. Cilok No. 7", "Bandung")
    val b = Address("Jl. Cilok No. 7", "Bandung")
    println(a.hashCode() == b.hashCode())
}
```

Output:

```text
true
```
