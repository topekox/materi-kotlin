# Latihan

Kerjakan sendiri terlebih dahulu, lalu buka jawabannya.

## 1. Diskon Warung

Buat function `discount(total: Int): Int` yang memberi potongan 10% jika total minimal 50000. Uji dengan beberapa data sekaligus.

??? example "Jawaban"

    ```kotlin
    package desa.warung

    fun discount(total: Int): Int = if (total >= 50_000) total - total / 10 else total
    ```

    ```kotlin
    package desa.warung

    import org.junit.jupiter.api.Assertions.assertEquals
    import org.junit.jupiter.params.ParameterizedTest
    import org.junit.jupiter.params.provider.CsvSource

    class DiscountTest {
        @ParameterizedTest
        @CsvSource("10000, 10000", "49999, 49999", "50000, 45000", "100000, 90000")
        fun checkDiscount(total: Int, expected: Int) {
            assertEquals(expected, discount(total))
        }
    }
    ```

    Hasilnya:

    ```text
    DiscountTest > checkDiscount(int, int) > [1] "10000", "10000" PASSED

    DiscountTest > checkDiscount(int, int) > [2] "49999", "49999" PASSED

    DiscountTest > checkDiscount(int, int) > [3] "50000", "45000" PASSED

    DiscountTest > checkDiscount(int, int) > [4] "100000", "90000" PASSED
    ```

## 2. Nama Kosong

Pastikan `VillagerRegistry` tidak menyimpan apa pun jika namanya kosong.

??? example "Jawaban"

    ```kotlin
    package desa.warung

    import org.junit.jupiter.api.Test
    import org.junit.jupiter.api.assertThrows
    import org.mockito.Mockito

    class BlankNameTest {
        @Test
        fun blankNameIsNotSaved() {
            val store = Mockito.mock(ResidentStore::class.java)

            assertThrows<IllegalArgumentException> {
                VillagerRegistry(store).register("  ")
            }
            Mockito.verifyNoInteractions(store)
        }
    }
    ```

    Hasilnya:

    ```text
    BlankNameTest > blankNameIsNotSaved() PASSED
    ```
