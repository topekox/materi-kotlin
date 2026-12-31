# Pewarisan di Test

Anotasi test ikut **diwariskan**. Kode persiapan yang berulang cukup ditulis di class induk.

```kotlin
package desa.warung

import org.junit.jupiter.api.BeforeEach

abstract class BaseCalculatorTest {
    protected val calculator = Calculator()

    @BeforeEach
    fun greet() = println("Siapkan sempoa")
}
```

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test

class ChildCalculatorTest : BaseCalculatorTest() {
    @Test
    fun add() {
        assertEquals(7, calculator.add(3, 4))
    }
}
```

Hasilnya:

```text
ChildCalculatorTest > add() STANDARD_OUT
    Siapkan sempoa

ChildCalculatorTest > add() PASSED
```

`ChildCalculatorTest` otomatis menjalankan `greet()` sebelum setiap test.

## Lewat Interface

Interface juga bisa mewariskan anotasi test. Keuntungannya, satu class boleh memakai beberapa interface.

```kotlin
package desa.warung

import org.junit.jupiter.api.BeforeEach

interface AnnouncedTest {
    @BeforeEach
    fun announce() = println("Test dimulai")
}
```

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test

class InterfaceCalculatorTest : AnnouncedTest {
    @Test
    fun add() {
        assertEquals(9, Calculator().add(4, 5))
    }
}
```

Hasilnya:

```text
InterfaceCalculatorTest > add() STANDARD_OUT
    Test dimulai

InterfaceCalculatorTest > add() PASSED
```
