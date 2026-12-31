# Dependency Injection di Test

Dari mana `TestInfo` berasal? JUnit mengisi parameter function test lewat **`ParameterResolver`**. Ini disebut *dependency injection*, dan kita bisa membuat resolver sendiri.

```kotlin
package desa.warung

import org.junit.jupiter.api.extension.ExtensionContext
import org.junit.jupiter.api.extension.ParameterContext
import org.junit.jupiter.api.extension.ParameterResolver
import java.util.Random

class RandomParameterResolver : ParameterResolver {
    private val random = Random()

    override fun supportsParameter(
        parameterContext: ParameterContext,
        extensionContext: ExtensionContext
    ): Boolean = parameterContext.parameter.type == Random::class.java

    override fun resolveParameter(
        parameterContext: ParameterContext,
        extensionContext: ExtensionContext
    ): Any = random
}
```

Daftarkan dengan `@ExtendWith`:

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.extension.ExtendWith
import java.util.Random

@ExtendWith(RandomParameterResolver::class)
class RandomTest {
    @Test
    fun addRandomNumbers(random: Random) {
        val first = random.nextInt(1000)
        val second = random.nextInt(1000)

        assertEquals(first + second, Calculator().add(first, second))
    }
}
```

Hasilnya:

```text
RandomTest > addRandomNumbers(Random) PASSED
```

Jika resolver lebih dari satu, tulis `@ExtendWith` beberapa kali.
