# Test dengan Parameter

`@ParameterizedTest` menjalankan test yang sama dengan data berbeda. Gunakan sebagai pengganti `@Test`.

| Sumber data | Isinya |
|---|---|
| `@ValueSource` | Daftar angka, teks, dan sejenisnya |
| `@EnumSource` | Nilai enum |
| `@MethodSource` | Hasil function di `companion object` |
| `@CsvSource` | Baris data CSV |
| `@CsvFileSource` | File CSV |
| `@ArgumentsSource` | Class `ArgumentsProvider` |

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.params.ParameterizedTest
import org.junit.jupiter.params.provider.CsvSource
import org.junit.jupiter.params.provider.MethodSource
import org.junit.jupiter.params.provider.ValueSource

class ParameterTest {
    companion object {
        @JvmStatic
        fun prices(): List<Int> = listOf(1000, 2000, 5000)
    }

    private val calculator = Calculator()

    @ParameterizedTest(name = "harga {0}")
    @ValueSource(ints = [10, 20, 30])
    fun doubleValue(value: Int) {
        assertEquals(value * 2, calculator.add(value, value))
    }

    @ParameterizedTest
    @MethodSource("prices")
    fun doublePrice(price: Int) {
        assertEquals(price * 2, calculator.add(price, price))
    }

    @ParameterizedTest
    @CsvSource("1, 2, 3", "10, 5, 15")
    fun addFromCsv(first: Int, second: Int, expected: Int) {
        assertEquals(expected, calculator.add(first, second))
    }
}
```

Hasilnya:

```text
ParameterTest > doublePrice(int) > [1] 1000 PASSED

ParameterTest > doublePrice(int) > [2] 2000 PASSED

ParameterTest > doublePrice(int) > [3] 5000 PASSED

ParameterTest > doubleValue(int) > harga 10 PASSED

ParameterTest > doubleValue(int) > harga 20 PASSED

ParameterTest > doubleValue(int) > harga 30 PASSED

ParameterTest > addFromCsv(int, int, int) > [1] "1", "2", "3" PASSED

ParameterTest > addFromCsv(int, int, int) > [2] "10", "5", "15" PASSED
```

## @EnumSource

Test dijalankan untuk setiap nilai enum.

```kotlin
package desa.warung

enum class MarketDay { LEGI, PAHING, PON, WAGE, KLIWON }
```

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertTrue
import org.junit.jupiter.params.ParameterizedTest
import org.junit.jupiter.params.provider.EnumSource

class MarketDayTest {
    @ParameterizedTest
    @EnumSource(MarketDay::class)
    fun nameIsNotEmpty(day: MarketDay) {
        assertTrue(day.name.isNotEmpty())
    }
}
```

Hasilnya:

```text
MarketDayTest > nameIsNotEmpty(MarketDay) > [1] LEGI PASSED

MarketDayTest > nameIsNotEmpty(MarketDay) > [2] PAHING PASSED

MarketDayTest > nameIsNotEmpty(MarketDay) > [3] PON PASSED

MarketDayTest > nameIsNotEmpty(MarketDay) > [4] WAGE PASSED

MarketDayTest > nameIsNotEmpty(MarketDay) > [5] KLIWON PASSED
```

## @CsvFileSource

Data bisa disimpan di file, misalnya `app/src/test/resources/prices.csv`:

```csv
name,price,quantity,total
Pecel,7000,2,14000
Wedang,3000,3,9000
```

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.params.ParameterizedTest
import org.junit.jupiter.params.provider.CsvFileSource

class PriceFileTest {
    @ParameterizedTest(name = "{0}")
    @CsvFileSource(resources = ["/prices.csv"], numLinesToSkip = 1)
    fun totalPrice(name: String, price: Int, quantity: Int, total: Int) {
        assertEquals(total, price * quantity)
    }
}
```

Hasilnya:

```text
PriceFileTest > totalPrice(String, int, int, int) > "Pecel" PASSED

PriceFileTest > totalPrice(String, int, int, int) > "Wedang" PASSED
```

`numLinesToSkip = 1` melewati baris judul.

## @ArgumentsSource

Untuk data yang perlu disusun lewat kode, buat class `ArgumentsProvider`:

```kotlin
package desa.warung

import org.junit.jupiter.api.extension.ExtensionContext
import org.junit.jupiter.params.provider.Arguments
import org.junit.jupiter.params.provider.ArgumentsProvider
import org.junit.jupiter.params.support.ParameterDeclarations
import java.util.stream.Stream

class AddProvider : ArgumentsProvider {
    override fun provideArguments(
        parameters: ParameterDeclarations,
        context: ExtensionContext
    ): Stream<out Arguments> = Stream.of(
        Arguments.of(1, 1, 2),
        Arguments.of(20, 22, 42)
    )
}
```

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.params.ParameterizedTest
import org.junit.jupiter.params.provider.ArgumentsSource

class ProviderTest {
    @ParameterizedTest
    @ArgumentsSource(AddProvider::class)
    fun add(first: Int, second: Int, expected: Int) {
        assertEquals(expected, Calculator().add(first, second))
    }
}
```

Hasilnya:

```text
ProviderTest > add(int, int, int) > [1] 1, 1, 2 PASSED

ProviderTest > add(int, int, int) > [2] 20, 22, 42 PASSED
```
