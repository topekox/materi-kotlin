# Verifikasi di Mocking

Jika function mengembalikan nilai, lupa memanggil dependency biasanya langsung ketahuan. Bagaimana dengan function yang hanya **menyimpan** data?

```kotlin
package desa.warung

interface ResidentStore {
    fun insert(villager: Villager)
}
```

```kotlin
package desa.warung

import java.util.UUID

class VillagerRegistry(private val store: ResidentStore) {
    fun register(name: String): Villager {
        require(name.isNotBlank()) { "Nama warga kosong" }

        val villager = Villager(UUID.randomUUID().toString(), name)
        store.insert(villager)
        return villager
    }
}
```

## Test yang Kurang

Jika test hanya memeriksa nilai kembalian, baris `store.insert(villager)` boleh dihapus dan test **tetap lolos**. Data warga tidak tersimpan, tetapi tidak ada yang tahu.

## Test dengan Verifikasi

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.extension.ExtendWith
import org.mockito.Mock
import org.mockito.Mockito
import org.mockito.junit.jupiter.MockitoExtension

@ExtendWith(MockitoExtension::class)
class VillagerRegistryTest {
    @Mock
    lateinit var store: ResidentStore

    @Test
    fun registerSavesVillager() {
        val villager = VillagerRegistry(store).register("Tumini")

        assertEquals("Tumini", villager.name)
        Mockito.verify(store, Mockito.times(1)).insert(villager)
    }
}
```

Hasilnya:

```text
VillagerRegistryTest > registerSavesVillager() PASSED
```

Sekarang hapus baris `store.insert(villager)` pada `VillagerRegistry`. Test-nya gagal:

```text
VillagerRegistryTest > registerSavesVillager() FAILED
    org.mockito.exceptions.verification.WantedButNotInvoked at VillagerRegistryTest.kt:20
```

| Verifikasi | Memastikan |
|---|---|
| `times(n)` | Dipanggil tepat `n` kali |
| `never()` | Tidak pernah dipanggil |
| `atLeastOnce()` | Minimal sekali |

!!! tip "mockito-kotlin"
    Matcher bawaan Mockito seperti `any()` bisa bermasalah dengan tipe non-null Kotlin. Library [mockito-kotlin](https://github.com/mockito/mockito-kotlin) menyediakan versi yang ramah Kotlin.

## Memeriksa Data yang Dikirim

`ArgumentCaptor` menangkap object yang diterima mock, supaya isinya bisa diperiksa. `never()` memastikan function tidak dipanggil sama sekali.

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import org.junit.jupiter.api.extension.ExtendWith
import org.mockito.ArgumentCaptor
import org.mockito.Captor
import org.mockito.Mock
import org.mockito.Mockito
import org.mockito.junit.jupiter.MockitoExtension

@ExtendWith(MockitoExtension::class)
class CaptorTest {
    @Mock
    lateinit var store: ResidentStore

    @Captor
    lateinit var captor: ArgumentCaptor<Villager>

    @Test
    fun captureSavedVillager() {
        VillagerRegistry(store).register("Mbah Karyo")

        Mockito.verify(store).insert(captor.capture() ?: Villager("", ""))
        assertEquals("Mbah Karyo", captor.value.name)
    }

    @Test
    fun blankNameNeverSaved() {
        assertThrows<IllegalArgumentException> { VillagerRegistry(store).register(" ") }

        Mockito.verify(store, Mockito.never()).insert(Villager("1", " "))
    }
}
```

Hasilnya:

```text
CaptorTest > captureSavedVillager() PASSED

CaptorTest > blankNameNeverSaved() PASSED
```

`captor.capture()` mengembalikan `null` di Java, sedangkan parameter `insert` di Kotlin tidak boleh `null`. Karena itu diberi nilai pengganti dengan `?:`.
