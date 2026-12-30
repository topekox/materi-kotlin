# Tipe Data Number

Tipe data Number digunakan untuk mengolah data dalam bentuk angka. Tipe data Number dibagi menjadi dua yaitu:

1. Integer
2. Floating Point

## 1. Integer

```kotlin
fun main() {
    // Tipe data Integer
    var age: Byte = 30 //tipe data byte
    var height: Int = 175 //tipe data int
    var distance: Short = 2000 //tipe data short
    var balance: Long = 1000000L //tipe data long

    println(age)
    println(height)
    println(distance)
    println(balance)
}
```

Output:

```text
30
175
2000
1000000
```

Daya tampung setiap tipe data Integer:

| Tipe data | Ukuran | Nilai minimum | Nilai maksimum |
|---|---|---|---|
| `Byte` | 8 bit | -128 | 127 |
| `Short` | 16 bit | -32.768 | 32.767 |
| `Int` | 32 bit | -2.147.483.648 | 2.147.483.647 |
| `Long` | 64 bit | -9.223.372.036.854.775.808 | 9.223.372.036.854.775.807 |

## 2. Floating Point

| Tipe data | Ukuran | Ketelitian |
|---|---|---|
| `Float` | 32 bit | sekitar 6-7 digit desimal |
| `Double` | 64 bit | sekitar 15-16 digit desimal |

```kotlin
fun main() {
    // Tipe data Float Floating
    var temperature: Float = 30.50F //tipe data float
    var amount: Double = 3045560.30 //tipe data double

    println(temperature)
    println(amount)
}
```

Output:

```text
30.5
3045560.3
```

## ✅ Literals

Literal digunakan untuk merepresentasikan nilai tertentu dari suatu tipe data dalam bentuk teks. Contoh `0x` untuk hexadesimal dan `0b` untuk binary.

```kotlin
fun main() {
    var decimalLiteral: Int = 100
    var hexadecimalLiteral: Int = 0xFF
    var binaryLiteral: Int = 0b001

    println(decimalLiteral)
    println(hexadecimalLiteral)
    println(binaryLiteral)
}
```

Output

```text
100
255
1
```

## ✅ Underscore

Underscore digunakan sebagai penanda, tidak akan berpengaruh pada saat kompilasi.

```kotlin
fun main() {
    // Underscore
    var ages: Byte = 3_0
    var heights: Int = 1_7_5
    var distances: Short = 2_000
    var balances: Long = 1_000_000L

    println(ages)
    println(heights)
    println(distances)
    println(balances)
}
```

Output:

```text
30
175
2000
1000000
```

## ✅ Conversion

Kita dapat melakukan konversi antar tipe data.

!!! warning
    Ketika melakukan conversi tipe data perlu diperhatikan range dari daya tampung masing-masing tipe data. Melakukan konversi dari tipe data dengan range yang kecil ke range yang besar tidak menjadi masalah (contoh dari `Byte` ke `Int`), berbeda jika dari range besar ke yang lebih kecil (contoh `Double` ke `Int`), pastikan untuk memperhatikan daya tampung dari masing-masing tipe data.

```kotlin
// Conversion
var number: Int = 300

var byte: Byte = number.toByte()
var short: Short = number.toShort()
var int: Int = number.toInt()
var long: Long = number.toLong()
var float: Float = number.toFloat()
var double: Double = number.toDouble()
```

### Contoh data yang berubah saat konversi

`Byte` hanya menampung sampai `127`, sehingga nilai `300` tidak muat. Konversi dari `Double` ke `Int` membuang angka di belakang koma, bukan membulatkannya.

```kotlin
fun main() {
    val number: Int = 300
    println(number.toByte())
    println(3.99.toInt())
}
```

Output:

```text
44
3
```

## ✅ Overflow

Overflow terjadi ketika hasil perhitungan melewati daya tampung tipe data. Kotlin tidak menampilkan error; nilainya berputar ke sisi minimum.

```kotlin
fun main() {
    val max: Int = Int.MAX_VALUE
    println(max)
    println(max + 1)
    println(max.toLong() + 1)
}
```

Output:

```text
2147483647
-2147483648
2147483648
```

Gunakan `Long` jika hasil perhitungan dapat melewati batas `Int`.

## ✅ Type Inference

Kotlin dapat menentukan tipe data dari nilainya, sehingga tipe data boleh tidak ditulis.

| Kode | Tipe data |
|---|---|
| `val a = 10` | `Int` |
| `val b = 10L` | `Long` |
| `val c = 10.5` | `Double` |
| `val d = 10.5F` | `Float` |
