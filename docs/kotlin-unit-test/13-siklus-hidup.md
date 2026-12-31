# Siklus Hidup Test

Secara bawaan JUnit membuat **object test baru untuk setiap function** (`PER_METHOD`). Data di property tidak terbawa ke test lain.

Dengan `PER_CLASS`, object dibuat sekali dan dipakai bersama.

```kotlin
package desa.warung

import org.junit.jupiter.api.AfterAll
import org.junit.jupiter.api.BeforeAll
import org.junit.jupiter.api.MethodOrderer
import org.junit.jupiter.api.Order
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.TestInstance
import org.junit.jupiter.api.TestMethodOrder

@TestInstance(TestInstance.Lifecycle.PER_CLASS)
@TestMethodOrder(MethodOrderer.OrderAnnotation::class)
class QueueTest {
    private var queue = 0

    @BeforeAll
    fun start() = println("Mulai antrean")

    @AfterAll
    fun finish() = println("Total antrean: $queue")

    @Test
    @Order(1)
    fun paijoComes() {
        queue++
        println("Antrean ke-$queue: Paijo")
    }

    @Test
    @Order(2)
    fun euisComes() {
        queue++
        println("Antrean ke-$queue: Neng Euis")
    }
}
```

Hasilnya:

```text
QueueTest STANDARD_OUT
    Mulai antrean

QueueTest > paijoComes() STANDARD_OUT
    Antrean ke-1: Paijo

QueueTest > paijoComes() PASSED

QueueTest > euisComes() STANDARD_OUT
    Antrean ke-2: Neng Euis

QueueTest > euisComes() PASSED

QueueTest STANDARD_OUT
    Total antrean: 2
```

| | `PER_METHOD` (bawaan) | `PER_CLASS` |
|---|---|---|
| Object test | Baru tiap function | Satu per class |
| Nilai property | Kembali ke awal | Terbawa |
| `@BeforeAll` | Harus di `companion object` | Boleh function biasa |
