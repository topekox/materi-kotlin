# Random Order

`shuffled()` membuat salinan dengan urutan acak. Data aslinya tidak berubah.

```kotlin
fun main() {
    val queue = listOf("Paijo", "Bejo", "Tumini", "Painem")

    println(queue.shuffled())
    println(queue)
}
```

Contoh output (baris pertama bisa berbeda):

```text
[Tumini, Paijo, Painem, Bejo]
[Paijo, Bejo, Tumini, Painem]
```

Untuk mengacak `MutableList` di tempat, gunakan `shuffle()`.
