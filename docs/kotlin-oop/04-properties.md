# Properties

Properties adalah data yang dimiliki object. Cara membuatnya sama seperti variable: `var` untuk data yang bisa diubah dan `val` untuk data yang tetap.

```kotlin
class Person {
    var name: String = ""
    var nickname: String? = null
    val species: String = "Manusia"
}
```

Di dalam class, properties biasa harus langsung diberi nilai awal.

## Mengakses dan Mengubah Properties

Gunakan tanda titik `.` setelah nama object:

```kotlin
class Person {
    var name: String = ""
    var nickname: String? = null
    val species: String = "Manusia"
}

fun main() {
    val bambang = Person()
    bambang.name = "Bambang"
    bambang.nickname = "Bams"

    val siti = Person()
    siti.name = "Siti"

    println("${bambang.name} (${bambang.nickname})")
    println("${siti.name} (${siti.nickname})")
    println(siti.species)
}
```

Output:

```text
Bambang (Bams)
Siti (null)
Manusia
```

Mengubah data `bambang` tidak memengaruhi `siti`, karena setiap object menyimpan datanya sendiri.

## Properties `val` Tidak Bisa Diubah

```kotlin
class Person {
    val species: String = "Manusia"
}

fun main() {
    val bambang = Person()
    bambang.species = "Kucing" // error
}
```

Pesan error compiler:

```text
error: 'val' cannot be reassigned.
```

!!! info "`val` pada variable dan `var` pada properties"
    `val bambang` berarti variable-nya tidak bisa diganti ke object lain. Properties `var` di dalam object tersebut tetap bisa diubah.
