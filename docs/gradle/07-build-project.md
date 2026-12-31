# Build Project

Project biasanya berisi dua jenis kode: kode program di `src/main` dan kode test di `src/test`.

| Perintah | Yang dikerjakan |
|---|---|
| `./gradlew classes` | Mengompilasi kode program |
| `./gradlew test` | Mengompilasi dan menjalankan test |
| `./gradlew build` | Test, pemeriksaan, dan pengemasan |
| `./gradlew clean` | Menghapus folder `build` |

## Contoh Unit Test

`app/src/test/kotlin/desa/warung/AppTest.kt`:

```kotlin
package desa.warung

import kotlin.test.Test
import kotlin.test.assertEquals

class AppTest {
    @Test
    fun greetingIsCorrect() {
        assertEquals("Sugeng rawuh di Warung Paijo", App().greeting)
    }
}
```

```bash
./gradlew test
```

Jika semua test lolos, hasilnya `BUILD SUCCESSFUL`. Jika ada yang gagal, laporannya ada di `app/build/reports/tests/test/index.html`.

!!! tip "Tidak mengulang pekerjaan"
    Gradle melewati task yang masukannya tidak berubah dan menandainya `UP-TO-DATE`, sehingga build berikutnya lebih cepat.
