# Latihan

Kerjakan sendiri terlebih dahulu, lalu buka jawabannya.

## 1. Pesanan Bersamaan

Ambil harga tiga menu secara bersamaan (masing-masing butuh 1 detik), lalu jumlahkan.

??? example "Jawaban"

    ```kotlin
    import kotlinx.coroutines.*

    suspend fun priceOf(price: Int): Int {
        delay(1000)
        return price
    }

    fun main() = runBlocking<Unit> {
        val total = listOf(7000, 5000, 3000)
            .map { async { priceOf(it) } }
            .awaitAll()
            .sum()

        println("Total: $total")
    }
    ```

    Hasilnya:

    ```text
    Total: 15000
    ```

## 2. Batas Waktu

Tampilkan `"Antrean penuh"` jika pelayanan lebih dari 1 detik.

??? example "Jawaban"

    ```kotlin
    import kotlinx.coroutines.*

    fun main() = runBlocking<Unit> {
        val result = withTimeoutOrNull(1000) {
            delay(3000)
            "Dilayani"
        }

        println(result ?: "Antrean penuh")
    }
    ```

    Hasilnya:

    ```text
    Antrean penuh
    ```

## 3. Flow Harga Mahal

Dari flow harga, tampilkan hanya yang di atas 5000 dalam format `Rp...`.

??? example "Jawaban"

    ```kotlin
    import kotlinx.coroutines.*
    import kotlinx.coroutines.flow.*

    fun main() = runBlocking<Unit> {
        flowOf(3000, 7000, 12000)
            .filter { it > 5000 }
            .map { "Rp$it" }
            .collect { println(it) }
    }
    ```

    Hasilnya:

    ```text
    Rp7000
    Rp12000
    ```
