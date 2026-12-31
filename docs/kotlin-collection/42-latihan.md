# Latihan

Kerjakan sendiri terlebih dahulu, lalu buka jawabannya untuk membandingkan.

## 1. Daftar Hadir Ronda

Dari daftar `"Paijo", "Bejo", "Paijo", "Tumini", "Bejo", "Paijo"`, tampilkan berapa kali setiap orang hadir.

??? example "Jawaban"

    ```kotlin
    fun main() {
        val attendance = listOf("Paijo", "Bejo", "Paijo", "Tumini", "Bejo", "Paijo")
        println(attendance.groupingBy { it }.eachCount())
    }
    ```

    Output:

    ```text
    {Paijo=3, Bejo=2, Tumini=1}
    ```

## 2. Panen Terbanyak

Dari data petani dan hasil panennya, tampilkan dua nama dengan panen terbanyak.

??? example "Jawaban"

    ```kotlin
    fun main() {
        val harvest = mapOf("Paijo" to 30, "Bejo" to 75, "Tumini" to 50)

        val top = harvest.entries
            .sortedByDescending { it.value }
            .take(2)
            .map { it.key }

        println(top)
    }
    ```

    Output:

    ```text
    [Bejo, Tumini]
    ```

## 3. Utang Warung

Dari daftar pasangan nama dan utang, jumlahkan utang setiap orang.

??? example "Jawaban"

    ```kotlin
    fun main() {
        val notes = listOf("Bejo" to 5_000, "Paijo" to 2_000, "Bejo" to 3_000)

        val totals = notes
            .groupBy({ it.first }, { it.second })
            .mapValues { it.value.sum() }

        println(totals)
    }
    ```

    Output:

    ```text
    {Bejo=8000, Paijo=2000}
    ```

## 4. Hobi Unik

Kumpulkan semua hobi warga tanpa ada yang kembar, lalu urutkan.

??? example "Jawaban"

    ```kotlin
    fun main() {
        val hobbies = listOf(
            listOf("Mancing", "Ronda"),
            listOf("Arisan", "Mancing"),
        )

        println(hobbies.flatten().toSet().sorted())
    }
    ```

    Output:

    ```text
    [Arisan, Mancing, Ronda]
    ```
