# Exception

Exception adalah error yang terjadi ketika program berjalan. Jika tidak ditangani, program akan berhenti.

Beberapa exception yang sering ditemui:

| Exception | Contoh penyebab |
|---|---|
| `ArithmeticException` | Membagi Integer dengan `0` |
| `NumberFormatException` | `"abc".toInt()` |
| `ArrayIndexOutOfBoundsException` | Mengakses index array yang tidak ada |
| `NullPointerException` | Memakai `!!` pada nilai `null` |
| `IllegalArgumentException` | Argument tidak sesuai aturan |

## `try` dan `catch`

Kode yang mungkin error ditulis di dalam `try`. Jika terjadi exception, blok `catch` dijalankan dan program dapat berlanjut.

```kotlin
fun main() {
    try {
        println(10 / 0)
        println("Baris ini tidak dijalankan")
    } catch (e: ArithmeticException) {
        println("Terjadi error: ${e.message}")
    }

    println("Program tetap berjalan")
}
```

Output:

```text
Terjadi error: / by zero
Program tetap berjalan
```

## Beberapa `catch`

```kotlin
fun hitung(a: String, b: String) {
    try {
        println(a.toInt() / b.toInt())
    } catch (e: NumberFormatException) {
        println("Input harus berupa angka")
    } catch (e: ArithmeticException) {
        println("Tidak dapat membagi dengan nol")
    }
}

fun main() {
    hitung("10", "2")
    hitung("10", "abc")
    hitung("10", "0")
}
```

Output:

```text
5
Input harus berupa angka
Tidak dapat membagi dengan nol
```

## `finally`

Blok `finally` selalu dijalankan, baik terjadi exception maupun tidak. Biasanya dipakai untuk membersihkan resource, seperti menutup file.

```kotlin
fun main() {
    try {
        println("abc".toInt())
    } catch (e: NumberFormatException) {
        println("Bukan angka")
    } finally {
        println("Selesai")
    }
}
```

Output:

```text
Bukan angka
Selesai
```

Alur lengkapnya:

```mermaid
flowchart TD
    A[Jalankan blok try] --> B{Terjadi exception?}
    B -->|Tidak| C[Jalankan finally]
    B -->|Ya| D{Ada catch yang cocok?}
    D -->|Ya| E[Jalankan catch]
    E --> C
    C --> F[Lanjut ke kode berikutnya]
    D -->|Tidak| G[Jalankan finally]
    G --> H[Program berhenti dengan error]
```

## `try` sebagai Expression

Seperti `if` dan `when`, `try` dapat menghasilkan nilai:

```kotlin
fun main() {
    val angka = try {
        "abc".toInt()
    } catch (e: NumberFormatException) {
        0
    }

    println(angka)
}
```

Output:

```text
0
```

!!! tip "Untuk konversi angka"
    `"abc".toIntOrNull() ?: 0` memberikan hasil yang sama dengan kode yang lebih singkat.

## Membuat Exception dengan `throw`

Gunakan `throw` untuk menghentikan proses ketika data tidak sesuai aturan:

```kotlin
fun setUmur(umur: Int) {
    if (umur < 0) {
        throw IllegalArgumentException("Umur tidak boleh negatif")
    }
    println("Umur: $umur")
}

fun main() {
    setUmur(25)

    try {
        setUmur(-1)
    } catch (e: IllegalArgumentException) {
        println(e.message)
    }
}
```

Output:

```text
Umur: 25
Umur tidak boleh negatif
```

Pengecekan argument seperti ini dapat disingkat dengan `require`:

```kotlin
fun setUmur(umur: Int) {
    require(umur >= 0) { "Umur tidak boleh negatif" }
    println("Umur: $umur")
}
```

## Kesimpulan

- `try` berisi kode yang mungkin error, dan `catch` menanganinya.
- `finally` selalu dijalankan.
- `throw` dan `require` dipakai untuk menolak data yang tidak sesuai.
- Tangkap exception yang spesifik, bukan `Exception` secara umum, agar error lain tidak ikut tersembunyi.
