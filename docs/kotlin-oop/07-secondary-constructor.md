# Secondary Constructor

Sebuah class dapat memiliki constructor tambahan yang disebut **secondary constructor**. Constructor ini ditulis di dalam class dengan kata kunci `constructor`.

Jika class memiliki primary constructor, setiap secondary constructor wajib memanggilnya melalui `this(...)`:

```kotlin
class Address(paramStreet: String, paramCity: String, paramCountry: String) {
    val street: String = paramStreet
    val city: String = paramCity
    val country: String = paramCountry

    constructor(paramStreet: String, paramCity: String) :
        this(paramStreet, paramCity, "Indonesia") {
        println("Negara tidak diisi, memakai Indonesia")
    }
}

fun main() {
    val address1 = Address("Jl. Cilok No. 7", "Bandung")
    val address2 = Address("Jl. Sushi No. 3", "Osaka", "Jepang")

    println("${address1.street}, ${address1.city}, ${address1.country}")
    println("${address2.street}, ${address2.city}, ${address2.country}")
}
```

Output:

```text
Negara tidak diisi, memakai Indonesia
Jl. Cilok No. 7, Bandung, Indonesia
Jl. Sushi No. 3, Osaka, Jepang
```

## Urutan Pemanggilan

Primary constructor beserta blok `init` selalu selesai lebih dulu, baru isi secondary constructor dijalankan:

```kotlin
class Car(paramBrand: String, paramYear: Int) {
    init {
        println("init: $paramBrand $paramYear")
    }

    constructor(paramBrand: String) : this(paramBrand, 2025) {
        println("secondary constructor")
    }
}

fun main() {
    Car("Bajaj Turbo")
}
```

Output:

```text
init: Bajaj Turbo 2025
secondary constructor
```

## Tanpa Primary Constructor

Class juga boleh hanya memiliki secondary constructor:

```kotlin
class Address {
    var street: String = ""
    var city: String = ""

    constructor(paramStreet: String) {
        street = paramStreet
    }

    constructor(paramStreet: String, paramCity: String) : this(paramStreet) {
        city = paramCity
    }
}

fun main() {
    val address = Address("Jl. Seblak No. 9", "Garut")
    println("${address.street}, ${address.city}")
}
```

Output:

```text
Jl. Seblak No. 9, Garut
```

!!! tip "Pertimbangkan default value"
    Pada contoh `Address` pertama, `paramCountry: String = "Indonesia"` di primary constructor memberikan hasil yang sama dengan kode lebih sedikit. Secondary constructor umumnya baru diperlukan jika proses pembuatannya memang berbeda.
