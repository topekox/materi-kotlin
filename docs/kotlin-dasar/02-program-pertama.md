# Program Pertama

## Membuat Project Kotlin dengan IntelliJ IDEA

Di tutorial ini kita akan menggunakan [IntelliJ IDEA](https://www.jetbrains.com/idea/), karena environment untuk Kotlin sudah bundle dengan IDE ini sehingga kita tidak perlu dipusingkan dengan konfigurasi environment secara manual.

### 1. Membuat project baru

![Jendela New Project di IntelliJ IDEA](../assets/images/kotlin/project-baru.png)

!!! tip
    Agar project lebih fleksibel dibuka pada IDE lain pilih Maven atau Gradle pada bagian Build System

### 2. Membuat file Kotlin

Di file inilah kita akan menulis kode Kotlin. Kenapa bukan class? Karena class nanti akan dipelajari pada materi Kotlin Object Oriented Programming.

![Membuat file Kotlin di IntelliJ IDEA](../assets/images/kotlin/file-kotlin.png)

## Program Pertama

### Function `main` tanpa argumen

```kotlin
fun main() {
    println("Halo Bro")
}
```

Output

```text
Halo Bro
```

### Function `main` dengan argumen

```kotlin
fun main(args: Array<String>) {
    println(args.contentToString())
}
```

Output:

```text
[]
```

Output di atas kosong karena program dijalankan tanpa argumen. Pembahasan lengkapnya ada di [Main Parameter](40-main-parameter.md).

## `print` dan `println`

`println()` menampilkan teks lalu pindah baris, sedangkan `print()` tidak pindah baris.

```kotlin
fun main() {
    print("Halo ")
    print("Bro")
    println("!")
    println("Baris baru")
}
```

Output:

```text
Halo Bro!
Baris baru
```

## Komentar

Komentar adalah catatan di dalam kode. Compiler mengabaikan komentar.

```kotlin
fun main() {
    // Komentar satu baris
    println("Halo") // Komentar juga bisa di akhir baris

    /*
     Komentar
     beberapa baris
    */
    println("Bro")
}
```

Output:

```text
Halo
Bro
```

!!! info "Titik koma"
    Kotlin tidak mewajibkan titik koma `;` di akhir baris.
