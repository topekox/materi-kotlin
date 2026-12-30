# Tipe Data Boolean

Tipe data boolean adalah tipe data yang hanya memiliki 2 nilai, yaitu benar atau salah. Tipe data boolean di kotlin direpresentasikan dengan kata kunci `Boolean`. Nilai benar direpresentasikan dengan kata kunci `true`. Nilai salah direpresentasikan dengan kata kunci `false`.


```kotlin
fun main() {
    var benar: Boolean = true
    var salah: Boolean = false

    println(benar)
    println(salah)
}
```

Output:

```text
true
false
```

## Boolean dari Perbandingan

Nilai Boolean lebih sering berasal dari hasil perbandingan daripada ditulis langsung:

```kotlin
fun main() {
    val umur = 20
    val dewasa: Boolean = umur >= 18

    println(dewasa)
    println(!dewasa)
}
```

Output:

```text
true
false
```

Lihat [Operasi Perbandingan](11-operasi-perbandingan.md) dan [Operasi Logika](12-operasi-logika.md).
