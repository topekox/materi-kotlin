# Array

Array adalah tipe data yang berisikan kumpulan data dengan tipe yang sama. Tipe data array di Kotlin direpresentasikan dengan kata kunci Array.

## Membuat array

```kotlin
val users: Array<String> = arrayOf("Ucup", "Ade", "Recky")
```

## Index dalam array

Index dalam array dimulai dari `0`, jadi dari contoh di atas maka akan sebagai berikut:

| Index | Data |
| --- | --- |
| 0 | Ucup |
| 1 | Ade |
| 2 | Recky |

## Operasi array

|Operasi|Keterangan|
|---|---|
|`size`|Untuk mendapatkan panjang Array|
|`get(index)`|Mendapat data di posisi index|
|`[index]`|Mendapat data di posisi index|
|`set(index, value)`|Mengubah data di posisi index|
|`[index] = value`|Mengubah data di posisi index|

Contoh:

```kotlin
val users: Array<String> = arrayOf("Ucup", "Ade", "Recky")

val ucup: String = users[0]
println(ucup)

// users.set(0, "Aco")
users[0] = "Aco"
println(users[0])
println(users.size)
```

Output:

```text
Ucup
Aco
3
```

## Array Nullable

Secara standard data di Array di Kotlin tidak boleh null. Jika kita butuh membuat Array yang datanya boleh null, kita bisa menggunakan `?` (tanda tanya).

```kotlin
val members: Array<String?> = arrayOfNulls(3)
members.set(0, "Ayu")
members.set(1, null)
members.set(2, null)

println(members.contentToString())
```

Output:

```text
[Ayu, null, null]
```

## Menampilkan dan Membandingkan Array

`println(array)` tidak menampilkan isi array. Gunakan `contentToString()`. Untuk membandingkan isi dua array, gunakan `contentEquals()`, bukan `==`.

```kotlin
fun main() {
    val a = arrayOf(1, 2, 3)
    val b = arrayOf(1, 2, 3)

    println(a.contentToString())
    println(a == b)
    println(a.contentEquals(b))
}
```

Output:

```text
[1, 2, 3]
false
true
```

## Array Tipe Data Dasar

Kotlin menyediakan array khusus untuk tipe data dasar, seperti `IntArray`, `DoubleArray`, dan `BooleanArray`.

```kotlin
fun main() {
    val nilai: IntArray = intArrayOf(80, 75, 90)

    println(nilai.sum())
    println(nilai.max())
    println(nilai.average())
}
```

Output:

```text
245
90
81.66666666666667
```

!!! warning "Index di luar batas"
    Mengakses index yang tidak ada, misalnya `users[10]`, menghasilkan `ArrayIndexOutOfBoundsException`. Gunakan `getOrNull(10)` jika index belum tentu ada.

Ukuran array tidak dapat diubah. Jika jumlah datanya berubah-ubah, gunakan [Collection](43-collection.md).
