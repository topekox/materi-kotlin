# Membuat Test

Test di JUnit cukup berupa **class** berisi **function** yang diberi anotasi `@Test`.

- Kode program disimpan di `src/main/kotlin`, kode test di `src/test/kotlin`.
- Nama class test biasanya nama class yang diuji ditambah `Test`.

## Class yang Diuji

`src/main/kotlin/desa/warung/Calculator.kt`:

```kotlin
package desa.warung

class Calculator {
    fun add(first: Int, second: Int): Int = first + second

    fun divide(first: Int, second: Int): Int {
        require(second != 0) { "Tidak bisa dibagi nol" }
        return first / second
    }
}
```

## Test-nya

`src/test/kotlin/desa/warung/CalculatorTest.kt`:

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test

class CalculatorTest {
    private val calculator = Calculator()

    @Test
    fun addTwoNumbers() {
        val result = calculator.add(10, 10)

        assertEquals(20, result)
    }
}
```

Hasilnya:

```text
CalculatorTest > addTwoNumbers() PASSED
```

!!! tip "Nama function dengan backtick"
    Di Kotlin, nama function test boleh berupa kalimat: ``fun `menambah dua angka`()``.

## Pola Arrange, Act, Assert

Test lebih mudah dibaca jika disusun dalam tiga langkah:

| Langkah | Kegiatan | Pada contoh di atas |
|---|---|---|
| Arrange | Siapkan object dan data | `calculator` |
| Act | Jalankan yang diuji | `calculator.add(10, 10)` |
| Assert | Periksa hasilnya | `assertEquals(20, result)` |

## Membaca Hasil Test

Setelah `./gradlew test`, buka `app/build/reports/tests/test/index.html` di browser untuk melihat daftar test yang lolos, gagal, dan dilewati. Di IntelliJ IDEA, test juga bisa dijalankan lewat ikon segitiga hijau di samping nama class atau function.

## Contoh Test yang Gagal

Ubah `assertEquals(20, result)` menjadi `assertEquals(25, result)`, lalu jalankan lagi:

```text
CalculatorTest > addTwoNumbers() FAILED
    org.opentest4j.AssertionFailedError at CalculatorTest.kt:13
```

Gradle menyebut jenis kesalahan, file, dan nomor barisnya.
