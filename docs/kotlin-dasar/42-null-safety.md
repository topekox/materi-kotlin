# Null Safety

`null` berarti tidak memiliki nilai. Pada banyak bahasa pemrograman, memakai data yang `null` menyebabkan program berhenti dengan `NullPointerException`. Kotlin mencegahnya sejak kompilasi dengan membedakan tipe data yang boleh `null` dan yang tidak.

## Nullable dan Non-Nullable

| Tipe data | Boleh `null`? |
|---|---|
| `String` | Tidak |
| `String?` | Ya |

Contoh berikut tidak dapat dikompilasi:

```kotlin
val name: String = null // error
```

Tambahkan `?` agar variable boleh berisi `null`:

```kotlin
val name: String? = null
```

## Mengecek `null` dengan `if`

Setelah dicek, Kotlin otomatis menganggap nilainya bukan `null`. Fitur ini disebut **smart cast**.

```kotlin
fun printLength(name: String?) {
    if (name != null) {
        println(name.length)
    } else {
        println("Tidak ada nama")
    }
}

fun main() {
    printLength("Ucup")
    printLength(null)
}
```

Output:

```text
4
Tidak ada nama
```

## Safe Call `?.`

`?.` hanya mengakses data jika nilainya bukan `null`. Jika `null`, hasilnya `null`.

```kotlin
fun main() {
    val a: String? = "Ucup"
    val b: String? = null

    println(a?.length)
    println(b?.length)
}
```

Output:

```text
4
null
```

## Elvis Operator `?:`

`?:` memberikan nilai pengganti ketika nilai di sebelah kirinya `null`.

```kotlin
fun main() {
    val name: String? = null

    println(name ?: "Tanpa Nama")
    println(name?.length ?: 0)
}
```

Output:

```text
Tanpa Nama
0
```

## Safe Call dengan `let`

Gunakan `?.let` untuk menjalankan beberapa kode hanya jika nilainya bukan `null`:

```kotlin
fun main() {
    val email: String? = "ucup@example.com"

    email?.let {
        println("Mengirim pesan ke $it")
        println("Selesai")
    }
}
```

Output:

```text
Mengirim pesan ke ucup@example.com
Selesai
```

## Operator `!!`

`!!` memaksa Kotlin menganggap nilainya bukan `null`. Jika ternyata `null`, program berhenti dengan `NullPointerException`.

```kotlin
val name: String? = null
println(name!!.length) // NullPointerException
```

!!! warning "Hindari `!!`"
    Gunakan `?.`, `?:`, atau pengecekan `if`. Pakai `!!` hanya jika Anda benar-benar yakin nilainya tidak mungkin `null`.

## Memilih Cara Menangani `null`

```mermaid
flowchart TD
    A{Nilainya bisa null?} -->|Tidak| B["Pakai tipe biasa: String"]
    A -->|Ya| C{Ada nilai pengganti?}
    C -->|Ya| D["Pakai ?:"]
    C -->|Tidak| E{Perlu menjalankan beberapa kode?}
    E -->|Ya| F["Pakai if atau ?.let"]
    E -->|Tidak| G["Pakai ?."]
```

## Kesimpulan

| Penulisan | Keterangan |
|---|---|
| `String?` | Tipe data yang boleh `null` |
| `a?.length` | Mengakses data jika `a` bukan `null` |
| `a ?: b` | Memakai `b` jika `a` bernilai `null` |
| `a?.let { }` | Menjalankan blok jika `a` bukan `null` |
| `a!!` | Memaksa, error jika `a` bernilai `null` |
