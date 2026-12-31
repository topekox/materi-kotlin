# Menonaktifkan Test

Kadang ada test yang sedang bermasalah dan belum sempat diperbaiki. Menghapus `@Test` membuatnya hilang tanpa jejak. Pakai `@Disabled` supaya tetap tercatat sebagai **skipped**.

```kotlin
package desa.warung

import org.junit.jupiter.api.Disabled
import org.junit.jupiter.api.Test

class DisabledTest {
    @Disabled("Menunggu Mbah Karyo selesai memperbaiki timbangan")
    @Test
    fun notReadyYet() {
    }
}
```

Hasilnya:

```text
DisabledTest > notReadyYet() SKIPPED
```

!!! tip
    Selalu tulis alasannya, supaya orang lain tahu kapan test boleh diaktifkan lagi.
