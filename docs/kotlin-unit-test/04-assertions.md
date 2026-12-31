# Menggunakan Assertions

**Assertion** memastikan hasil sesuai harapan. Jangan memakai `if else` lalu `println`, karena test akan tetap dianggap lolos.

| Function | Memastikan |
|---|---|
| `assertEquals(expected, actual)` | Nilainya sama |
| `assertNotNull(value)` | Tidak `null` |
| `assertTrue(condition)` | Bernilai `true` |
| `assertThrows<T> { }` | Kode melempar exception `T` |
| `assertAll( )` | Semua diperiksa, walau ada yang gagal |

`src/test/kotlin/desa/warung/AssertionTest.kt`:

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Assertions.assertTrue
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertAll
import org.junit.jupiter.api.assertThrows

class AssertionTest {
    private val calculator = Calculator()

    @Test
    fun divideSuccess() {
        assertEquals(10, calculator.divide(100, 10), "100 / 10 harusnya 10")
    }

    @Test
    fun divideByZero() {
        val error = assertThrows<IllegalArgumentException> {
            calculator.divide(100, 0)
        }

        assertEquals("Tidak bisa dibagi nol", error.message)
    }

    @Test
    fun checkManyThings() {
        assertAll(
            { assertEquals(2, calculator.add(1, 1)) },
            { assertTrue(calculator.add(5, 5) > 0) },
        )
    }
}
```

Hasilnya:

```text
AssertionTest > checkManyThings() PASSED

AssertionTest > divideSuccess() PASSED

AssertionTest > divideByZero() PASSED
```

!!! warning "Urutan parameter"
    Nilai harapan ditulis **lebih dulu**, hasil sebenarnya sesudahnya. Jika terbalik, pesan gagalnya membingungkan.

## Assertion Lainnya

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Assertions.assertFalse
import org.junit.jupiter.api.Assertions.assertIterableEquals
import org.junit.jupiter.api.Assertions.assertNotEquals
import org.junit.jupiter.api.Assertions.assertNull
import org.junit.jupiter.api.Assertions.assertSame
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertDoesNotThrow

class MoreAssertionTest {
    @Test
    fun otherChecks() {
        val names = listOf("Paijo", "Bejo")

        assertNotEquals("Tumini", names.first())
        assertFalse(names.isEmpty())
        assertNull(names.getOrNull(5))
        assertSame(names, names)
        assertIterableEquals(listOf("Paijo", "Bejo"), names)
        assertDoesNotThrow { names.first() }
    }

    @Test
    fun decimalNumbers() {
        assertEquals(0.3, 0.1 + 0.2, 0.0001)
    }
}
```

Hasilnya:

```text
MoreAssertionTest > decimalNumbers() PASSED

MoreAssertionTest > otherChecks() PASSED
```

!!! tip "Angka desimal"
    `0.1 + 0.2` tidak persis `0.3`. Untuk `Double`, beri batas selisih (*delta*) sebagai parameter ketiga.

## Menggagalkan Test

`fail()` langsung menggagalkan test dengan pesan yang kita tentukan. Cocok saat suatu keadaan seharusnya tidak pernah terjadi.

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.fail

class FailTest {
    @Test
    fun riceMustBeRecorded() {
        val stock = mapOf("beras" to 5)
        val rice = stock["beras"] ?: fail("Stok beras tidak tercatat")

        assertEquals(5, rice)
    }
}
```

Hasilnya:

```text
FailTest > riceMustBeRecorded() PASSED
```

Jika kunci `"beras"` pada `FailTest` diganti `"gula"`, `fail()` terpanggil:

```text
FailTest > riceMustBeRecorded() FAILED
    org.opentest4j.AssertionFailedError at FailTest.kt:11
```
