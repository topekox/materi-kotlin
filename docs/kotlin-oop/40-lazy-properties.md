# Lazy Properties

Properties `lazy` baru dihitung ketika pertama kali diakses. Hasilnya kemudian disimpan, sehingga akses berikutnya tidak menghitung ulang.

```kotlin
class Warung {
    val menu: List<String> by lazy {
        println("Mengambil daftar menu...")
        listOf("Seblak", "Cilok", "Es Teh")
    }
}

fun main() {
    val warung = Warung()
    println("Warung dibuka")

    println(warung.menu)
    println(warung.menu)
}
```

Output:

```text
Warung dibuka
Mengambil daftar menu...
[Seblak, Cilok, Es Teh]
[Seblak, Cilok, Es Teh]
```

Teks `Mengambil daftar menu...` hanya muncul satu kali, dan baru muncul setelah `Warung dibuka`.

## Kapan Digunakan?

Gunakan `lazy` untuk data yang berat dibuat dan belum tentu dipakai, misalnya membaca file atau membuka koneksi database.

## `lazy` dan `lateinit`

| | `by lazy` | `lateinit` |
|---|---|---|
| Jenis properties | `val` | `var` |
| Yang mengisi | Dihitung otomatis saat diakses | Kita isi sendiri |
| Lupa diisi | Tidak mungkin terjadi | Exception |
| Tipe data dasar seperti `Int` | Bisa | Tidak bisa |
