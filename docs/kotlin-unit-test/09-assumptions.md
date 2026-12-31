# Menggunakan Assumptions

**Assumptions** adalah cara lebih singkat untuk membatalkan test. Bentuknya mirip assertion, tetapi jika tidak terpenuhi test dibatalkan, bukan gagal.

```kotlin
package desa.warung

import org.junit.jupiter.api.Assumptions.assumeTrue
import org.junit.jupiter.api.Test

class AssumptionTest {
    @Test
    fun onlyInDevelopment() {
        assumeTrue(System.getenv("PROFILE") == "DEV")

        println("Berjalan di DEV")
    }
}
```

Hasil tanpa `PROFILE`:

```text
AssumptionTest > onlyInDevelopment() SKIPPED
```

Hasil dengan `PROFILE=DEV`:

```text
AssumptionTest > onlyInDevelopment() STANDARD_OUT
    Berjalan di DEV

AssumptionTest > onlyInDevelopment() PASSED
```

| Function | Test lanjut jika |
|---|---|
| `assumeTrue(x)` | `x` bernilai `true` |
| `assumeFalse(x)` | `x` bernilai `false` |
