# Function Overriding

**Overriding** adalah menulis ulang function milik parent di class child. Function di parent harus ditandai `open`, dan di child ditandai `override`.

```kotlin
open class Employee(val name: String) {
    open fun sayHello(name: String) {
        println("Halo $name, saya ${this.name}")
    }
}

class Manager(name: String) : Employee(name) {
    override fun sayHello(name: String) {
        println("Halo $name, saya Manager ${this.name}")
    }
}

class Intern(name: String) : Employee(name)

fun main() {
    Employee("Paijo").sayHello("Tuti")
    Manager("Mbah Karyo").sayHello("Tuti")
    Intern("Udin").sayHello("Tuti")
}
```

Output:

```text
Halo Tuti, saya Paijo
Halo Tuti, saya Manager Mbah Karyo
Halo Tuti, saya Udin
```

`Intern` tidak melakukan override, sehingga memakai function milik `Employee`.

## Menghentikan Overriding dengan `final`

Function yang sudah di-override tetap terbuka untuk child berikutnya. Tambahkan `final` untuk menutupnya:

```kotlin
open class Employee(val name: String) {
    open fun sayHello() = println("Halo, saya $name")
}

open class Manager(name: String) : Employee(name) {
    final override fun sayHello() = println("Halo, saya Manager $name")
}

class SuperManager(name: String) : Manager(name) {
    override fun sayHello() = println("Halo, saya Super Manager $name") // error
}
```

## Overloading dan Overriding

| | Overloading | Overriding |
|---|---|---|
| Letak | Umumnya di class yang sama | Di class child |
| Nama function | Sama | Sama |
| Parameter | Harus berbeda | Harus sama |
| Kata kunci | Tidak ada | `open` dan `override` |
