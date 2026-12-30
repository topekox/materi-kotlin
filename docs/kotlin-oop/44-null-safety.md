# Null Safety pada Object

Dasar `?.`, `?:`, dan `!!` sudah dibahas di [Null Safety](../kotlin-dasar/42-null-safety.md). Sub bab ini membahas penerapannya pada object yang saling berhubungan.

```kotlin
data class Friend(val name: String)

fun sayHello(friend: Friend?) {
    val name = friend?.name ?: "Teman Khayalan"
    println("Halo $name")
}

fun main() {
    sayHello(Friend("Siti Kerupuk"))
    sayHello(null)
}
```

Output:

```text
Halo Siti Kerupuk
Halo Teman Khayalan
```

## Safe Call Berantai

Jika object berisi object lain yang bisa `null`, safe call dapat disambung. Jika salah satunya `null`, hasil akhirnya `null`:

```kotlin
class City(val name: String)
class Address(val city: City?)
class Person(val name: String, val address: Address?)

fun printCity(person: Person) {
    println("${person.name}: ${person.address?.city?.name ?: "alamat tidak jelas"}")
}

fun main() {
    printCity(Person("Bambang Gorengan", Address(City("Bandung"))))
    printCity(Person("Cak Wifi", Address(null)))
    printCity(Person("Paijo Rebahan", null))
}
```

Output:

```text
Bambang Gorengan: Bandung
Cak Wifi: alamat tidak jelas
Paijo Rebahan: alamat tidak jelas
```

## Keluar Lebih Awal

`?:` juga bisa diikuti `return` atau `throw`. Setelah baris itu, nilainya pasti tidak `null`:

```kotlin
class Person(val name: String?, val age: Int)

fun introduce(person: Person?) {
    val p = person ?: return println("Tidak ada orang")
    val name = p.name ?: return println("Tidak mau mengaku")

    println("$name, umur ${p.age}")
}

fun main() {
    introduce(Person("Neng Cilok", 22))
    introduce(Person(null, 30))
    introduce(null)
}
```

Output:

```text
Neng Cilok, umur 22
Tidak mau mengaku
Tidak ada orang
```

## Smart Cast Gagal pada Properties `var`

Properties `var` bisa berubah setelah dicek, sehingga Kotlin tidak mau melakukan smart cast:

```kotlin
class Person(var nickname: String?)

fun printLength(person: Person) {
    if (person.nickname != null) {
        println(person.nickname.length) // error
    }
}
```

Solusinya, simpan dulu ke `val`:

```kotlin
class Person(var nickname: String?)

fun printLength(person: Person) {
    val nickname = person.nickname
    if (nickname != null) {
        println(nickname.length)
    }
}

fun main() {
    printLength(Person("Bamgor"))
}
```

Output:

```text
6
```
