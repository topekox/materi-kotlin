# Input dari Keyboard

Program sering membutuhkan data dari pengguna ketika program berjalan. Di Kotlin, kita bisa membaca satu baris input dari keyboard dengan `readln()`.

## Membaca Teks

`readln()` menunggu pengguna mengetik lalu menekan ++enter++. Hasilnya selalu bertipe `String`.

```kotlin
fun main() {
    print("Nama: ")
    val nama = readln()

    println("Halo $nama")
}
```

Contoh hasil, dengan `Ucup` diketik oleh pengguna:

```text
Nama: Ucup
Halo Ucup
```

## Membaca Angka

Karena hasilnya `String`, input harus dikonversi sebelum dihitung:

```kotlin
fun main() {
    print("Angka pertama: ")
    val a = readln().toInt()

    print("Angka kedua: ")
    val b = readln().toInt()

    println("$a + $b = ${a + b}")
}
```

Contoh hasil:

```text
Angka pertama: 10
Angka kedua: 20
10 + 20 = 30
```

!!! warning "Input yang bukan angka"
    `toInt()` menghasilkan `NumberFormatException` jika pengguna mengetik teks seperti `abc`.

## Input yang Lebih Aman

`toIntOrNull()` menghasilkan `null` jika input bukan angka, sehingga program dapat meminta input lagi:

```kotlin
fun main() {
    var umur: Int? = null

    while (umur == null) {
        print("Umur: ")
        umur = readln().toIntOrNull()

        if (umur == null) {
            println("Masukkan angka yang benar")
        }
    }

    println("Umur Anda $umur tahun")
}
```

Contoh hasil:

```text
Umur: abc
Masukkan angka yang benar
Umur: 25
Umur Anda 25 tahun
```

## Membaca Beberapa Nilai dalam Satu Baris

```kotlin
fun main() {
    print("Masukkan beberapa angka: ")
    val angka = readln().split(" ").map { it.toInt() }

    println("Total: ${angka.sum()}")
}
```

Contoh hasil:

```text
Masukkan beberapa angka: 10 20 30
Total: 60
```

`split(" ")` memecah teks berdasarkan spasi, lalu `map` mengubah setiap bagian menjadi `Int`.

## Kesimpulan

- `readln()` membaca satu baris input sebagai `String`.
- Gunakan `toInt()` atau `toDouble()` untuk mengubahnya menjadi angka.
- Gunakan `toIntOrNull()` jika input belum tentu benar.
