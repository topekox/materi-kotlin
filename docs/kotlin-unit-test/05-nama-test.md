# Mengubah Nama Test

## @DisplayName

`@DisplayName` memberi deskripsi yang tampil di laporan test.

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.DisplayName
import org.junit.jupiter.api.Test

@DisplayName("Timbangan Cak Karjo")
class ScaleTest {
    @Test
    @DisplayName("Dua kali 2 kg menjadi 4 kg")
    fun addWeight() {
        assertEquals(4, Calculator().add(2, 2))
    }
}
```

Hasilnya:

```text
Timbangan Cak Karjo > Dua kali 2 kg menjadi 4 kg PASSED
```

## Display Name Generator

Supaya tidak menulis satu per satu, buat turunan `DisplayNameGenerator`:

```kotlin
package desa.warung

import org.junit.jupiter.api.DisplayNameGenerator
import java.lang.reflect.Method

class SentenceGenerator : DisplayNameGenerator.Standard() {
    override fun generateDisplayNameForMethod(
        enclosingInstanceTypes: List<Class<*>>,
        testClass: Class<*>,
        testMethod: Method
    ): String = "${testClass.simpleName}: ${testMethod.name}"
}
```

Pasang dengan `@DisplayNameGeneration`:

```kotlin
package desa.warung

import org.junit.jupiter.api.DisplayNameGeneration
import org.junit.jupiter.api.Test

@DisplayNameGeneration(SentenceGenerator::class)
class GeneratedNameTest {
    @Test
    fun checkStock() {
    }
}
```

Hasilnya:

```text
GeneratedNameTest > GeneratedNameTest: checkStock PASSED
```
