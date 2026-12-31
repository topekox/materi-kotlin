# Mocking di Test

Dengan `MockitoExtension`, mock cukup dibuat dengan anotasi `@Mock`.

## Contoh Kasus: Data Warga

```kotlin
package desa.warung

data class Villager(val id: String, val name: String)
```

```kotlin
package desa.warung

interface VillagerRepository {
    fun selectById(id: String): Villager?
}
```

```kotlin
package desa.warung

class VillagerFinder(private val repository: VillagerRepository) {
    fun get(id: String): Villager {
        require(id.isNotBlank()) { "Id warga tidak valid" }

        return repository.selectById(id)
            ?: throw NoSuchElementException("Warga tidak ditemukan")
    }
}
```

## Test

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.BeforeEach
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import org.junit.jupiter.api.extension.ExtendWith
import org.mockito.Mock
import org.mockito.Mockito
import org.mockito.junit.jupiter.MockitoExtension

@ExtendWith(MockitoExtension::class)
class VillagerFinderTest {
    @Mock
    lateinit var repository: VillagerRepository

    private lateinit var finder: VillagerFinder

    @BeforeEach
    fun setUp() {
        finder = VillagerFinder(repository)
    }

    @Test
    fun blankId() {
        assertThrows<IllegalArgumentException> { finder.get("   ") }
    }

    @Test
    fun notFound() {
        assertThrows<NoSuchElementException> { finder.get("999") }
    }

    @Test
    fun found() {
        Mockito.`when`(repository.selectById("1")).thenReturn(Villager("1", "Paijo"))

        assertEquals("Paijo", finder.get("1").name)
    }
}
```

Hasilnya:

```text
VillagerFinderTest > blankId() PASSED

VillagerFinderTest > found() PASSED

VillagerFinderTest > notFound() PASSED
```

`repository` hanyalah tiruan, jadi test ini tidak membutuhkan database.

## @InjectMocks

`@InjectMocks` membuat object yang diuji dan mengisinya dengan mock, sehingga `@BeforeEach` tidak diperlukan.

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.extension.ExtendWith
import org.mockito.InjectMocks
import org.mockito.Mock
import org.mockito.Mockito
import org.mockito.junit.jupiter.MockitoExtension

@ExtendWith(MockitoExtension::class)
class InjectMocksTest {
    @Mock
    lateinit var repository: VillagerRepository

    @InjectMocks
    lateinit var finder: VillagerFinder

    @Test
    fun found() {
        Mockito.`when`(repository.selectById("2")).thenReturn(Villager("2", "Bu Ratna"))

        assertEquals("Bu Ratna", finder.get("2").name)
    }
}
```

Hasilnya:

```text
InjectMocksTest > found() PASSED
```

!!! warning "UnnecessaryStubbingException"
    `MockitoExtension` menggagalkan test yang menyiapkan `when(...)` tetapi tidak pernah memakainya. Hapus persiapan yang tidak dibutuhkan.

Contoh: jika baris `assertEquals` pada `InjectMocksTest` dihapus, `when(...)` tidak terpakai dan hasilnya:

```text
InjectMocksTest > found() FAILED
    org.mockito.exceptions.misusing.UnnecessaryStubbingException at MockitoExtension.java:200
```
