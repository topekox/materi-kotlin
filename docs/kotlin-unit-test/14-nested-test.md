# Test di Dalam Test

Class test yang terlalu besar sulit dibaca. Kelompokkan dengan `inner class` beranotasi `@Nested`.

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Nested
import org.junit.jupiter.api.Test

class NestedCalculatorTest {
    private val calculator = Calculator()

    @Nested
    inner class Add {
        @Test
        fun positiveNumbers() {
            assertEquals(3, calculator.add(1, 2))
        }
    }

    @Nested
    inner class Divide {
        @Test
        fun positiveNumbers() {
            assertEquals(5, calculator.divide(10, 2))
        }
    }
}
```

Hasilnya:

```text
NestedCalculatorTest > Add > positiveNumbers() PASSED

NestedCalculatorTest > Divide > positiveNumbers() PASSED
```

Kata `inner` wajib, supaya class dalam bisa memakai property class luarnya.
