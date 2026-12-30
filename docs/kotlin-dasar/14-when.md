# When Expression

When Expression digunakan untuk melakukan percabangan di Kotlin selain `if`. When expression sangat sederhana dibandingkan `if`. Biasanya `when` expression digunakan untuk melakukan pengecekan ke kondisi dalam satu variable. When setara dengan `switch` pada bahasa pemrograman lain.

```mermaid
flowchart TD
    A([Mulai]) --> B{Cocok nilai 1?}
    B -->|Ya| C[Jalankan cabang 1]
    B -->|Tidak| D{Cocok nilai 2?}
    D -->|Ya| E[Jalankan cabang 2]
    D -->|Tidak| F[Jalankan else]
    C --> G[Lanjut ke kode berikutnya]
    E --> G
    F --> G
```

## 1️⃣ `when` Expression

```kotlin
val nilai = "A"

when (nilai) {
    "A" -> { println("Mantap") }
    "B" -> { println("Bagus") }
    "C" -> { println("Cukup") }
    "D" -> { println("Kurang") }
    else -> {
        println("Anda Tidak Lulus")
    }
}
```

Output:

```text
Mantap
```

## 2️⃣ `when` Expression Multiple Option

```kotlin
val nilai = "A"

when (nilai) {
    "A", "B", "C" -> { println("Lulus") }
    else -> { println("Tidak Lulus") }
}
```

Output:

```text
Lulus
```

## 3️⃣ `when` Expression In

```kotlin
val nilaiAkhir = 'D'
val nilaiLulus = arrayOf('A', 'B', 'C')

when(nilaiAkhir) {
    in nilaiLulus -> println("Lulus")
    !in nilaiLulus -> println("Tidak Lulus")
}
```

Output:

```text
Tidak Lulus
```

## 4️⃣ `when` Expression Is

__When is__ digunakan untuk meng-verifikasi tipe data:

```kotlin
val name: Any = 3
when (name) {
    is String -> println("Tipe datanya STRING")
    !is String -> println("Tipe datanya bukan STRING")
}
```

Output:

```text
Tipe datanya bukan STRING
```

## 5️⃣ `when` Sebagai Pengganti `If Else`

Selain pengecekan terhadap variable, `when` juga dapat digunakan sebagai pengganti `if else`. Untuk mengganti `if else` dengan `when`, kita tidak perlu menggunakan variable dalam (tanda kurung) `when`:

```kotlin
val examValue = 30
when {
    examValue >= 50 -> println("Lulus")
    examValue >= 0 -> println("Tidak Lulus")
    else -> println("Nilai tidak valid")
}
```

Output:

```text
Tidak Lulus
```

Kondisi dicek dari atas ke bawah, dan hanya cabang pertama yang cocok yang dijalankan.

## 6️⃣ `when` dengan Range dan Nilai Hasil

Sama seperti `if`, `when` dapat menghasilkan nilai yang disimpan ke variable. Kondisinya juga dapat berupa range.

```kotlin
fun main() {
    val nilai = 85

    val grade = when (nilai) {
        in 90..100 -> "A"
        in 80..<90 -> "B"
        in 70..<80 -> "C"
        else -> "D"
    }

    println("Grade: $grade")
}
```

Output:

```text
Grade: B
```

!!! warning "`else` pada when expression"
    Jika hasil `when` dipakai sebagai nilai, semua kemungkinan harus tertangani. Biasanya ini berarti `else` wajib ditulis.
