# Timeout di Test

`@Timeout` membuat test **gagal** jika berjalan terlalu lama.

```kotlin
package desa.warung

import org.junit.jupiter.api.Test
import org.junit.jupiter.api.Timeout
import java.util.concurrent.TimeUnit

class TimeoutTest {
    @Test
    @Timeout(value = 2, unit = TimeUnit.SECONDS)
    fun brewCoffee() {
        Thread.sleep(500)
    }
}
```

Hasilnya:

```text
TimeoutTest > brewCoffee() PASSED
```

Coba ubah `sleep` menjadi `3000`, test-nya gagal:

```text
TimeoutTest > brewCoffee() FAILED
    java.util.concurrent.TimeoutException at ForkJoinTask.java:387
> Task :app:test FAILED
5 actionable tasks: 2 executed, 3 up-to-date
```

## Timeout Satu Class dan assertTimeout

`@Timeout` pada class berlaku untuk setiap test di dalamnya. Jika yang ingin dibatasi hanya sebagian kode, pakai `assertTimeout`.

```kotlin
package desa.warung

import org.junit.jupiter.api.Test
import org.junit.jupiter.api.Timeout
import org.junit.jupiter.api.assertTimeout
import java.time.Duration

@Timeout(5)
class ClassTimeoutTest {
    @Test
    fun grindCoffee() {
        assertTimeout(Duration.ofSeconds(1)) {
            Thread.sleep(100)
        }
    }
}
```

Hasilnya:

```text
ClassTimeoutTest > grindCoffee() PASSED
```

Satuan bawaan `@Timeout` adalah detik.
