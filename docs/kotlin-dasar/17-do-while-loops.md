# Do While Loops

Do While Loop adalah perulangan yang hampir sama dengan While Loop. Yang membedakan adalah, pada Do While Loop, kode blok akan dijalankan dahulu, baru diakhir dilakukan pengecekan kondisi.

```mermaid
flowchart TD
    A([Mulai]) --> B[Jalankan blok do]
    B --> C{Kondisi true?}
    C -->|Ya| B
    C -->|Tidak| D([Selesai])
```

```kotlin
var i = 0

do {
    // block dalam 'do' akan selalu dieksekusi terlebih dahulu sebelum pengecekan kondisi pada 'while'
    println("Perulangan ke $i")
    i++
} while (i < 10)
```

Output

```text
Perulangan ke 0
Perulangan ke 1
Perulangan ke 2
Perulangan ke 3
Perulangan ke 4
Perulangan ke 5
Perulangan ke 6
Perulangan ke 7
Perulangan ke 8
Perulangan ke 9
```

## Perbedaan dengan `while`

Pada kondisi yang sejak awal `false`, `while` tidak berjalan sama sekali, sedangkan `do while` tetap berjalan satu kali.

```kotlin
fun main() {
    val i = 100

    while (i < 10) {
        println("while")
    }

    do {
        println("do while")
    } while (i < 10)
}
```

Output:

```text
do while
```
