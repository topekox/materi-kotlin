# Eksekusi Test Secara Paralel

Secara bawaan test berjalan bergantian. Untuk mempercepat, JUnit bisa menjalankannya bersamaan.

## 1. Aktifkan

Buat `src/test/resources/junit-platform.properties`:

```properties
junit.jupiter.execution.parallel.enabled=true
```

## 2. Tandai dengan @Execution

Tanpa anotasi ini, test tetap berjalan bergantian.

```kotlin
package desa.warung

import org.junit.jupiter.api.Test
import org.junit.jupiter.api.parallel.Execution
import org.junit.jupiter.api.parallel.ExecutionMode

@Execution(ExecutionMode.CONCURRENT)
class SlowTest {
    @Test
    fun boilWater() = Thread.sleep(3000)

    @Test
    fun cookRice() = Thread.sleep(3000)

    @Test
    fun fryTempe() = Thread.sleep(3000)
}
```

Hasilnya:

```text
SlowTest > boilWater() PASSED

SlowTest > cookRice() PASSED

SlowTest > fryTempe() PASSED
```

Ketiganya selesai sekitar 3 detik, bukan 9 detik (tergantung jumlah core prosesor).

!!! warning
    Jalankan paralel hanya jika test tidak berbagi data yang bisa berubah.

## Paralel untuk Semua Test

Daripada memberi `@Execution` satu per satu, paralel bisa dijadikan bawaan dengan menambah baris di `junit-platform.properties`:

```properties
junit.jupiter.execution.parallel.mode.default=concurrent
```

Test yang bergantung pada urutan atau berbagi data, seperti contoh `PER_CLASS`, bisa menjadi tidak stabil. Beri class tersebut `@Execution(ExecutionMode.SAME_THREAD)`.
