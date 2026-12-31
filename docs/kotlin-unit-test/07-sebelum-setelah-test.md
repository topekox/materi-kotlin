# Sebelum dan Setelah Test

| Anotasi | Dijalankan |
|---|---|
| `@BeforeAll` | Sekali, sebelum semua test |
| `@BeforeEach` | Sebelum **setiap** test |
| `@AfterEach` | Setelah **setiap** test |
| `@AfterAll` | Sekali, setelah semua test |

`@BeforeAll` dan `@AfterAll` harus berada di `companion object` dengan `@JvmStatic`.

```kotlin
package desa.warung

import org.junit.jupiter.api.AfterAll
import org.junit.jupiter.api.AfterEach
import org.junit.jupiter.api.BeforeAll
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test

class LifecycleHookTest {
    companion object {
        @BeforeAll
        @JvmStatic
        fun openShop() = println("Buka warung")

        @AfterAll
        @JvmStatic
        fun closeShop() = println("Tutup warung")
    }

    @BeforeEach
    fun cleanTable() = println("Lap meja")

    @AfterEach
    fun washDishes() = println("Cuci piring")

    @Test
    fun serveBejo() = println("Melayani Bejo")

    @Test
    fun serveTumini() = println("Melayani Tumini")
}
```

Hasilnya:

```text
LifecycleHookTest STANDARD_OUT
    Buka warung

LifecycleHookTest > serveTumini() STANDARD_OUT
    Lap meja
    Melayani Tumini
    Cuci piring

LifecycleHookTest > serveTumini() PASSED

LifecycleHookTest > serveBejo() STANDARD_OUT
    Lap meja
    Melayani Bejo
    Cuci piring

LifecycleHookTest > serveBejo() PASSED

LifecycleHookTest STANDARD_OUT
    Tutup warung
```

```mermaid
flowchart LR
    A["BeforeAll"] --> B["BeforeEach"] --> C["Test"] --> D["AfterEach"]
    D -->|test berikutnya| B
    D --> E["AfterAll"]
```
