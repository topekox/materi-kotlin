# equals() Function

Operator `==` sebenarnya memanggil function `equals()`. Bawaan dari `Any` hanya menghasilkan `true` jika keduanya object yang sama persis.

```kotlin
class Company(val name: String)

fun main() {
    val company1 = Company("PT Cilok Sejahtera")
    val company2 = Company("PT Cilok Sejahtera")

    println(company1 == company2)
    println(company1 == company1)
}
```

Output:

```text
false
true
```

Walaupun namanya sama, hasilnya `false` karena keduanya dua object berbeda.

## Mengubah Cara Membandingkan

Override `equals()` agar yang dibandingkan adalah isinya:

```kotlin
class Company(val name: String) {
    override fun equals(other: Any?): Boolean {
        if (this === other) return true
        return other is Company && other.name == name
    }

    override fun hashCode(): Int = name.hashCode()
}

fun main() {
    val company1 = Company("PT Cilok Sejahtera")
    val company2 = Company("PT Cilok Sejahtera")
    val company3 = Company("CV Rebahan Abadi")

    println(company1 == company2)
    println(company1 == company3)
    println(company1.equals("PT Cilok Sejahtera"))
    println(company1 === company2)
}
```

Output:

```text
true
false
false
false
```

- Parameter `other` bertipe `Any?` karena object dapat dibandingkan dengan apa pun, termasuk `null`.
- `===` tetap `false`, karena operator ini membandingkan referensinya dan tidak bisa diubah.

!!! warning "Selalu bersama `hashCode()`"
    Jika `equals()` di-override, `hashCode()` juga harus di-override. Alasannya dibahas pada sub bab berikutnya.
