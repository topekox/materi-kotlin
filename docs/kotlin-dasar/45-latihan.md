# Latihan

Kerjakan sendiri terlebih dahulu, lalu buka jawabannya untuk membandingkan. Jawaban Anda boleh berbeda selama hasilnya sama.

## 1. Ganjil atau Genap

Buat function `cekAngka(angka: Int): String` yang menghasilkan `"Genap"` atau `"Ganjil"`.

Materi: `%`, `if` expression.

??? example "Jawaban"

    ```kotlin
    fun cekAngka(angka: Int): String = if (angka % 2 == 0) "Genap" else "Ganjil"

    fun main() {
        println(cekAngka(10))
        println(cekAngka(7))
    }
    ```

    Output:

    ```text
    Genap
    Ganjil
    ```

## 2. FizzBuzz

Tampilkan angka 1 sampai 15. Ganti kelipatan 3 dengan `Fizz`, kelipatan 5 dengan `Buzz`, dan kelipatan keduanya dengan `FizzBuzz`.

Materi: `for`, `when`.

??? example "Jawaban"

    ```kotlin
    fun main() {
        for (i in 1..15) {
            when {
                i % 15 == 0 -> println("FizzBuzz")
                i % 3 == 0 -> println("Fizz")
                i % 5 == 0 -> println("Buzz")
                else -> println(i)
            }
        }
    }
    ```

    Output:

    ```text
    1
    2
    Fizz
    4
    Buzz
    Fizz
    7
    8
    Fizz
    Buzz
    11
    Fizz
    13
    14
    FizzBuzz
    ```

## 3. Tabel Perkalian

Buat function `tabel(angka: Int, sampai: Int = 5)` yang menampilkan tabel perkalian.

Materi: `for`, default parameter.

??? example "Jawaban"

    ```kotlin
    fun tabel(angka: Int, sampai: Int = 5) {
        for (i in 1..sampai) {
            println("$angka x $i = ${angka * i}")
        }
    }

    fun main() {
        tabel(7)
    }
    ```

    Output:

    ```text
    7 x 1 = 7
    7 x 2 = 14
    7 x 3 = 21
    7 x 4 = 28
    7 x 5 = 35
    ```

## 4. Palindrom

Buat extension function `String.isPalindrom()` yang mengecek apakah sebuah kata sama jika dibaca dari belakang. Abaikan huruf besar dan kecil.

Materi: extension function, `reversed()`.

??? example "Jawaban"

    ```kotlin
    fun String.isPalindrom(): Boolean {
        val kata = this.lowercase()
        return kata == kata.reversed()
    }

    fun main() {
        println("Katak".isPalindrom())
        println("Kotlin".isPalindrom())
    }
    ```

    Output:

    ```text
    true
    false
    ```

## 5. Bilangan Prima

Tampilkan semua bilangan prima dari 1 sampai 20.

Materi: perulangan, `return`, `filter`.

??? example "Jawaban"

    ```kotlin
    fun isPrima(angka: Int): Boolean {
        if (angka < 2) return false
        for (i in 2..<angka) {
            if (angka % i == 0) return false
        }
        return true
    }

    fun main() {
        println((1..20).filter { isPrima(it) })
    }
    ```

    Output:

    ```text
    [2, 3, 5, 7, 11, 13, 17, 19]
    ```

## 6. Rekap Nilai

Dari Map berisi nama dan nilai, tampilkan rata-rata nilai dan daftar nama yang lulus. Nilai lulus minimal 75.

Materi: `Map`, `filter`.

??? example "Jawaban"

    ```kotlin
    fun main() {
        val nilai = mapOf("Ucup" to 80, "Ade" to 70, "Recky" to 90)

        println("Rata-rata: ${nilai.values.average()}")
        println("Lulus: ${nilai.filter { it.value >= 75 }.keys}")
    }
    ```

    Output:

    ```text
    Rata-rata: 80.0
    Lulus: [Ucup, Recky]
    ```

## 7. Kalkulator

Buat function `hitung(a: Int, operator: String, b: Int): Int?` untuk `+`, `-`, `*`, dan `/`. Hasilnya `null` jika operator tidak dikenal atau pembaginya nol.

Materi: `when`, null safety.

??? example "Jawaban"

    ```kotlin
    fun hitung(a: Int, operator: String, b: Int): Int? {
        return when (operator) {
            "+" -> a + b
            "-" -> a - b
            "*" -> a * b
            "/" -> if (b == 0) null else a / b
            else -> null
        }
    }

    fun main() {
        println(hitung(10, "+", 5))
        println(hitung(10, "/", 2))
        println(hitung(10, "/", 0) ?: "Tidak dapat dihitung")
    }
    ```

    Output:

    ```text
    15
    5
    Tidak dapat dihitung
    ```
