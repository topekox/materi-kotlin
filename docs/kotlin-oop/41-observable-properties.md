# Observable Properties

Dengan `Delegates.observable`, kita dapat menjalankan kode setiap kali nilai properties berubah.

```kotlin
import kotlin.properties.Delegates

class Account(val owner: String) {
    var status: String by Delegates.observable("Online") { property, oldValue, newValue ->
        println("$owner: ${property.name} berubah dari $oldValue ke $newValue")
    }
}

fun main() {
    val account = Account("Paijo Rebahan")
    account.status = "Rebahan"
    account.status = "Tidur"
}
```

Output:

```text
Paijo Rebahan: status berubah dari Online ke Rebahan
Paijo Rebahan: status berubah dari Rebahan ke Tidur
```

| Parameter lambda | Isi |
|---|---|
| `property` | Informasi properties, misalnya namanya |
| `oldValue` | Nilai sebelum diubah |
| `newValue` | Nilai setelah diubah |

## Menolak Perubahan dengan `vetoable`

`Delegates.vetoable` mirip, tetapi lambdanya menentukan apakah perubahan boleh dilakukan:

```kotlin
import kotlin.properties.Delegates

class Oven {
    var temperature: Int by Delegates.vetoable(100) { _, _, newValue ->
        newValue <= 250
    }
}

fun main() {
    val oven = Oven()
    oven.temperature = 180
    println(oven.temperature)

    oven.temperature = 9_000
    println(oven.temperature)
}
```

Output:

```text
180
180
```

Nilai `9_000` ditolak, sehingga suhunya tetap `180`.
