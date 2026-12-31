# Membatalkan Test

Test bisa **dibatalkan** saat kondisinya tidak cocok, dengan melempar `TestAbortedException`. Hasilnya dihitung *skipped*, bukan gagal.

```kotlin
package desa.warung

import org.junit.jupiter.api.Test
import org.opentest4j.TestAbortedException

class AbortTest {
    @Test
    fun onlyInDevelopment() {
        if (System.getenv("PROFILE") != "DEV") {
            throw TestAbortedException("Bukan lingkungan DEV")
        }

        println("Berjalan di DEV")
    }
}
```

Hasil tanpa `PROFILE`:

```text
AbortTest > onlyInDevelopment() SKIPPED
```

Mengisi environment variable sebelum menjalankan test:

=== "PowerShell"

    ```powershell
    $env:PROFILE = "DEV"
    .\gradlew test --rerun
    ```

=== "Linux / macOS"

    ```bash
    PROFILE=DEV ./gradlew test --rerun
    ```

`--rerun` memaksa test dijalankan ulang walaupun kodenya tidak berubah.
