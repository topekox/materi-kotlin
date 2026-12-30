# Polymorphism

**Polymorphism** berarti "banyak bentuk". Dalam OOP, variable bertipe parent dapat berisi object dari child mana pun, dan function yang dijalankan mengikuti object aslinya.

```kotlin
open class Employee(val name: String) {
    open fun work() = println("$name bekerja")
}

class Manager(name: String) : Employee(name) {
    override fun work() = println("$name membuat jadwal rapat")
}

class Programmer(name: String) : Employee(name) {
    override fun work() = println("$name mencari titik koma yang hilang")
}

fun main() {
    var employee: Employee = Employee("Paijo Rebahan")
    employee.work()

    employee = Manager("Mbah Sinyal")
    employee.work()

    employee = Programmer("Cak Wifi")
    employee.work()
}
```

Output:

```text
Paijo Rebahan bekerja
Mbah Sinyal membuat jadwal rapat
Cak Wifi mencari titik koma yang hilang
```

Tipe variable-nya tetap `Employee`, tetapi hasilnya mengikuti object yang sedang disimpan.

```mermaid
flowchart LR
    A["employee.work()"] --> B{Object aslinya?}
    B -->|Employee| C[bekerja]
    B -->|Manager| D[membuat jadwal rapat]
    B -->|Programmer| E[mencari titik koma]
```

## Manfaatnya

Kode yang memakai `Employee` tidak perlu diubah ketika ada jenis karyawan baru:

```kotlin
interface Payment {
    fun pay(amount: Int)
}

class Cash : Payment {
    override fun pay(amount: Int) = println("Tunai $amount, tidak ada kembalian")
}

class QrCode : Payment {
    override fun pay(amount: Int) = println("Scan QR $amount, menunggu sinyal")
}

class Debt(val owner: String) : Payment {
    override fun pay(amount: Int) = println("$amount dicatat di buku utang $owner")
}

fun checkout(amount: Int, payment: Payment) {
    print("Bayar: ")
    payment.pay(amount)
}

fun main() {
    checkout(12_000, Cash())
    checkout(12_000, QrCode())
    checkout(12_000, Debt("Asep Kopling"))
}
```

Output:

```text
Bayar: Tunai 12000, tidak ada kembalian
Bayar: Scan QR 12000, menunggu sinyal
Bayar: 12000 dicatat di buku utang Asep Kopling
```

`checkout()` hanya mengenal `Payment`. Cara bayar baru cukup dibuat sebagai class baru.

## Batasan Tipe Parent

Melalui variable bertipe parent, hanya isi parent yang bisa diakses. Untuk isi child, lakukan [type check](18-type-check-casts.md) lebih dulu:

```kotlin
open class Employee(val name: String)

class Manager(name: String) : Employee(name) {
    fun holdMeeting() = println("$name memulai rapat")
}

fun main() {
    val employee: Employee = Manager("Mbah Sinyal")

    if (employee is Manager) {
        employee.holdMeeting()
    }
}
```

Output:

```text
Mbah Sinyal memulai rapat
```

## Rangkuman Pilar OOP

| Pilar | Arti | Dibahas di |
|---|---|---|
| Encapsulation | Menyembunyikan detail di dalam class | [Visibility Modifier](27-visibility-modifier.md) |
| Inheritance | Mewarisi isi class lain | [Inheritance](12-inheritance.md) |
| Abstraction | Menentukan kemampuan tanpa detailnya | [Abstract Class](22-abstract-class.md), [Interface](26-interface.md) |
| Polymorphism | Satu tipe, banyak bentuk | Sub bab ini |
