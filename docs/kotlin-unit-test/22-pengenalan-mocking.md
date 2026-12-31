# Pengenalan Mocking

Class sering bergantung pada class lain, misalnya service yang membutuhkan database. Untuk unit test, ketergantungan itu diganti dengan **mock**, yaitu object tiruan yang perilakunya kita tentukan.

```mermaid
flowchart LR
    T["Unit test"] --> S["VillagerFinder"]
    S --> M["VillagerRepository<br/>(mock)"]
    S -.->|tidak dipakai saat test| D[("Database")]
```

## Menambah Mockito

[Mockito](https://site.mockito.org/) adalah mocking framework populer di JVM. Tambahkan di `dependencies`:

```kotlin
dependencies {
    testImplementation("org.mockito:mockito-junit-jupiter:5.25.0")
}
```

## Contoh Pertama

```kotlin
package desa.warung

interface MenuBook {
    fun menuAt(number: Int): String?
}
```

```kotlin
package desa.warung

import org.junit.jupiter.api.Assertions.assertEquals
import org.junit.jupiter.api.Assertions.assertNull
import org.junit.jupiter.api.Test
import org.mockito.Mockito

class MockTest {
    @Test
    fun mockMenu() {
        val menuBook = Mockito.mock(MenuBook::class.java)
        Mockito.`when`(menuBook.menuAt(1)).thenReturn("Pecel")

        assertEquals("Pecel", menuBook.menuAt(1))
        assertEquals("Pecel", menuBook.menuAt(1))
        assertNull(menuBook.menuAt(2))

        Mockito.verify(menuBook, Mockito.times(2)).menuAt(1)
    }
}
```

Hasilnya:

```text
MockTest > mockMenu() PASSED
```

- `when(...).thenReturn(...)` menentukan jawaban mock. `when` adalah kata kunci Kotlin, sehingga ditulis dengan backtick.
- Pemanggilan yang belum ditentukan mengembalikan nilai bawaan, misalnya `null`.
- `verify` memeriksa apakah function dipanggil.

## Menghilangkan Peringatan Java Agent

Di JDK 21 ke atas, Mockito menampilkan peringatan *self-attaching*. Daftarkan Mockito sebagai Java agent di `app/build.gradle.kts`:

```kotlin
val mockitoAgent = configurations.create("mockitoAgent")

dependencies {
    mockitoAgent("org.mockito:mockito-core:5.25.0") { isTransitive = false }
}

tasks.test {
    jvmArgs("-javaagent:${mockitoAgent.asPath}")
}
```

## Membuat Mock Melempar Exception

`thenThrow` dipakai untuk meniru keadaan gagal. Matcher `anyInt()` berarti angka berapa pun.

```kotlin
package desa.warung

import org.junit.jupiter.api.Test
import org.junit.jupiter.api.assertThrows
import org.mockito.Mockito

class MockErrorTest {
    @Test
    fun kitchenClosed() {
        val menuBook = Mockito.mock(MenuBook::class.java)
        Mockito.`when`(menuBook.menuAt(Mockito.anyInt()))
            .thenThrow(IllegalStateException("Dapur tutup"))

        assertThrows<IllegalStateException> { menuBook.menuAt(7) }
    }
}
```

Hasilnya:

```text
MockErrorTest > kitchenClosed() PASSED
```
