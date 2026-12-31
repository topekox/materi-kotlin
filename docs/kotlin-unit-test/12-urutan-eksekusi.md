# Urutan Eksekusi Test

Urutan test secara bawaan **tidak boleh diandalkan**. Test yang baik berdiri sendiri. Jika memang perlu urutan, pakai `@TestMethodOrder`:

| Pengurut | Urutan |
|---|---|
| `MethodOrderer.MethodName` | Berdasarkan nama function |
| `MethodOrderer.DisplayName` | Berdasarkan display name |
| `MethodOrderer.OrderAnnotation` | Berdasarkan `@Order` |
| `MethodOrderer.Random` | Acak |

```kotlin
package desa.warung

import org.junit.jupiter.api.MethodOrderer
import org.junit.jupiter.api.Order
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.TestMethodOrder

@TestMethodOrder(MethodOrderer.OrderAnnotation::class)
class OrderTest {
    @Test
    @Order(3)
    fun eat() = println("3. Makan")

    @Test
    @Order(1)
    fun cook() = println("1. Masak")

    @Test
    @Order(2)
    fun serve() = println("2. Sajikan")
}
```

Hasilnya:

```text
OrderTest > cook() STANDARD_OUT
    1. Masak

OrderTest > cook() PASSED

OrderTest > serve() STANDARD_OUT
    2. Sajikan

OrderTest > serve() PASSED

OrderTest > eat() STANDARD_OUT
    3. Makan

OrderTest > eat() PASSED
```

## Membuat Pengurut Sendiri

```kotlin
package desa.warung

import org.junit.jupiter.api.MethodOrderer
import org.junit.jupiter.api.MethodOrdererContext

class ShortNameFirst : MethodOrderer {
    override fun orderMethods(context: MethodOrdererContext) {
        context.methodDescriptors.sortBy { it.method.name.length }
    }
}
```

Hasil `OrderTest` dengan pengurut ini (nama terpendek lebih dulu):

```text
OrderTest > eat() STANDARD_OUT
    3. Makan

OrderTest > eat() PASSED

OrderTest > cook() STANDARD_OUT
    1. Masak

OrderTest > cook() PASSED

OrderTest > serve() STANDARD_OUT
    2. Sajikan

OrderTest > serve() PASSED
```

Pasang dengan `@TestMethodOrder(ShortNameFirst::class)`.

!!! info
    Pengurut `Alphanumeric` pada materi lama sudah dihapus. Gantinya `MethodName`.
