# Test Berulang

`@RepeatedTest` menjalankan satu test berkali-kali. Informasi perulangan diambil dari `RepetitionInfo`.

```kotlin
package desa.warung

import org.junit.jupiter.api.DisplayName
import org.junit.jupiter.api.RepeatedTest
import org.junit.jupiter.api.RepetitionInfo

class RepeatTest {
    @DisplayName("Pukul kentongan")
    @RepeatedTest(value = 3, name = "{displayName} {currentRepetition} dari {totalRepetitions}")
    fun hitDrum(info: RepetitionInfo) {
        println("Tong ke-${info.currentRepetition}")
    }
}
```

Hasilnya:

```text
RepeatTest > Pukul kentongan > Pukul kentongan 1 dari 3 STANDARD_OUT
    Tong ke-1

RepeatTest > Pukul kentongan > Pukul kentongan 1 dari 3 PASSED

RepeatTest > Pukul kentongan > Pukul kentongan 2 dari 3 STANDARD_OUT
    Tong ke-2

RepeatTest > Pukul kentongan > Pukul kentongan 2 dari 3 PASSED

RepeatTest > Pukul kentongan > Pukul kentongan 3 dari 3 STANDARD_OUT
    Tong ke-3

RepeatTest > Pukul kentongan > Pukul kentongan 3 dari 3 PASSED
```
