# Informasi Test

Informasi test yang sedang berjalan bisa diambil lewat parameter `TestInfo`.

```kotlin
package desa.warung

import org.junit.jupiter.api.DisplayName
import org.junit.jupiter.api.Tag
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.TestInfo

class InfoTest {
    @Test
    @Tag("ronda")
    @DisplayName("Jadwal ronda Bams")
    fun showInfo(testInfo: TestInfo) {
        println("Nama: ${testInfo.displayName}")
        println("Tag: ${testInfo.tags}")
        println("Function: ${testInfo.testMethod.get().name}")
    }
}
```

Hasilnya:

```text
InfoTest > Jadwal ronda Bams STANDARD_OUT
    Nama: Jadwal ronda Bams
    Tag: [ronda]
    Function: showInfo

InfoTest > Jadwal ronda Bams PASSED
```
