# Tipe Data String

Tipe data string adalah tipe data yang berisikan data kumpulan karakter atau sederhananya adalah teks. Di kotlin, tipe data string direpresentasikan dengan kata kunci `String`. Untuk membuat string di kotlin, kita bisa menggunakan `"` (tanda petik 2) untuk teks satu baris, `"""` (tanda petik 2 sebanyak 3 kali) untuk teks lebih dari satu baris.

```kotlin
fun main() {

    var firstName: String = "Ucup"
    var lastName: String = "Topekox"
    var address: String = """
       Jl. Bangau No. 19
       Kelurahan Cocor Bebek,
       Kecamatan Rawa Bebek,
       Bekasi, Jawa Barat, Indonesia.
    """

    println(firstName)
    println(lastName)
    println(address)
}
```

Output:

```text
Ucup
Topekox

       Jl. Bangau No. 19
       Kelurahan Cocor Bebek,
       Kecamatan Rawa Bebek,
       Bekasi, Jawa Barat, Indonesia.
```

### `trimMargin()`

Untuk menghapus karakter kosong dalam String multiline dapat menggunakan `trimMargin()` yang secara otomatis akan menghapus karakter kosong sebelum tanda `|`:

```kotlin
var addressTrim: String = """
       |Jl. Bangau No. 19
       |Kelurahan Cocor Bebek,
       |Kecamatan Rawa Bebek,
       |Bekasi, Jawa Barat, Indonesia.
    """.trimMargin()

println(addressTrim)
```

Output:

```text
Jl. Bangau No. 19
Kelurahan Cocor Bebek,
Kecamatan Rawa Bebek,
Bekasi, Jawa Barat, Indonesia.
```

Untuk melakukan custom terhadap karakter `trimMargin()` dapat memasukan karakter ke dalam parameter `trimMargin()`, contoh:

```kotlin
var addressTrimCustom: String = """
       >Jl. Bangau No. 19
       >Kelurahan Cocor Bebek,
       >Kecamatan Rawa Bebek,
       >Bekasi, Jawa Barat, Indonesia.
    """.trimMargin(">")

println(addressTrimCustom)
```

Output:

```text
Jl. Bangau No. 19
Kelurahan Cocor Bebek,
Kecamatan Rawa Bebek,
Bekasi, Jawa Barat, Indonesia.
```

## Menggabungkan String

Untuk melakukan penggabungan data String, kita bisa menggunakan operator `+`

```kotlin
var fullName: String = firstName + " " + lastName

println(fullName)
```

Output:

```text
Ucup Topekox
```

### String Template

String template adalah kemampuan String di kotlin yang mendukung ekspresi template. Dengan string template, secara otomatis kita bisa mengakses data dari luar teks string. `$` adalah tanda yang digunakan untuk template ekspresi sederhana, seperti mengakses variable lain. `${ isi ekspresi }` adalah tanda yang digunakan untuk template ekspresi yang kompleks.

```kotlin
var fullNameTemplate: String = "$firstName $lastName"
var description: String = "$fullNameTemplate length is ${fullNameTemplate.length} character"

println(description)
```

Output:

```text
Ucup Topekox length is 12 character
```

## Operasi String

| Operasi | Keterangan |
|---|---|
| `length` | Jumlah karakter |
| `[index]` | Karakter di posisi index, dimulai dari `0` |
| `uppercase()` | Mengubah menjadi huruf besar |
| `lowercase()` | Mengubah menjadi huruf kecil |
| `trim()` | Menghapus spasi di awal dan akhir |
| `contains(text)` | Mengecek apakah terdapat teks tersebut |
| `replace(old, new)` | Mengganti teks |
| `substring(start, end)` | Mengambil sebagian teks, `end` tidak ikut |
| `split(delimiter)` | Memecah teks menjadi List |

```kotlin
fun main() {
    val text = "Belajar Kotlin"

    println(text.length)
    println(text[0])
    println(text.uppercase())
    println(text.contains("Kotlin"))
    println(text.replace("Belajar", "Suka"))
    println(text.substring(0, 7))
    println(text.split(" "))
}
```

Output:

```text
14
B
BELAJAR KOTLIN
true
Suka Kotlin
Belajar
[Belajar, Kotlin]
```

!!! info "String bersifat immutable"
    Operasi di atas menghasilkan String baru. Isi variable `text` tidak berubah.

## Konversi String ke Angka

`toInt()` akan error jika teksnya bukan angka. `toIntOrNull()` menghasilkan `null`, sehingga lebih aman.

```kotlin
fun main() {
    println("25".toInt() + 5)
    println("10.5".toDouble())
    println("abc".toIntOrNull())
}
```

Output:

```text
30
10.5
null
```
