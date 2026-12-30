# For Loops

Pada sebagian besar bahasa pemrograman, terdapat fitur yang bernama perulangan (loops). Salah satu fitur perulangan di Kotlin adalah `for`. For digunakan untuk melakukan perulangan **iterasi** dari data **iterator** (__Array__, __Range__, dan lain-lain).

```mermaid
flowchart TD
    A([Mulai]) --> B{Masih ada data?}
    B -->|Ya| C[Ambil data berikutnya]
    C --> D[Jalankan blok for]
    D --> B
    B -->|Tidak| E([Selesai])
```

## For Array

```kotlin
val days = arrayOf("Minggu", "Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu")

for (day in days) {
    println(day)
}
```

output:

```text
Minggu
Senin
Selasa
Rabu
Kamis
Jumat
Sabtu
```

## For Range

```kotlin
// for range dari data array
val days = arrayOf("Minggu", "Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu")
val sizeDays = days.size - 1
for (i in 0..sizeDays) {
    println("index $i = ${days.get(i)}")
}

// for range 1 s/d 20
for (value in 1..20) {
    println(value)
}

// for range 20 down ke 0 dengan step 5
for (value in 20 downTo 0 step 5) {
    println(value)
}
```

Output:

```text
index 0 = Minggu
index 1 = Senin
index 2 = Selasa
index 3 = Rabu
index 4 = Kamis
index 5 = Jumat
index 6 = Sabtu
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
20
15
10
5
0
```

## Index dan Nilai Sekaligus

Dibanding menghitung `size - 1` sendiri, gunakan `indices` untuk index saja, atau `withIndex()` untuk index dan nilainya:

```kotlin
fun main() {
    val buah = arrayOf("Apel", "Jeruk", "Mangga")

    for (i in buah.indices) {
        println("index $i")
    }

    for ((i, nama) in buah.withIndex()) {
        println("$i = $nama")
    }
}
```

Output:

```text
index 0
index 1
index 2
0 = Apel
1 = Jeruk
2 = Mangga
```

## Perulangan Bersarang

Perulangan dapat ditulis di dalam perulangan lain:

```kotlin
fun main() {
    for (baris in 1..3) {
        for (kolom in 1..baris) {
            print("*")
        }
        println()
    }
}
```

Output:

```text
*
**
***
```

## `repeat`

Jika hanya ingin mengulang beberapa kali, gunakan `repeat`:

```kotlin
fun main() {
    repeat(3) {
        println("Perulangan ke $it")
    }
}
```

Output:

```text
Perulangan ke 0
Perulangan ke 1
Perulangan ke 2
```
