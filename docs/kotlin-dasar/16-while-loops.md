# While Loops

While adalah salah satu perulangan yang sangat flexible, dimana kode `while` akan melakukan pengecekan kondisi, jika kondisi bernilai `true`, maka dia akan menjalankan blok `while`, dan terus diulangi sampai kondisi `while` bernilai `false`.

```mermaid
flowchart TD
    A([Mulai]) --> B{Kondisi true?}
    B -->|Ya| C[Jalankan blok while]
    C --> B
    B -->|Tidak| D([Selesai])
```

```kotlin
var i = 0

// jika kondisi while true, maka block while akan dieksekusi
while (i < 10) {
    println(i)
    i++
}
```

Output:

```text
0
1
2
3
4
5
6
7
8
9
```

!!! warning "Perulangan tanpa henti"
    Jika `i++` lupa ditulis, kondisi `i < 10` selalu `true` dan program tidak pernah selesai.

## Kapan Menggunakan `while`?

Gunakan `for` jika jumlah perulangannya sudah diketahui, dan `while` jika perulangan bergantung pada kondisi.

```kotlin
fun main() {
    var angka = 100
    var langkah = 0

    while (angka > 1) {
        angka /= 2
        langkah++
    }

    println("Selesai dalam $langkah langkah")
}
```

Output:

```text
Selesai dalam 6 langkah
```
