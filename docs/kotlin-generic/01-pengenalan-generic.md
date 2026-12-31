# Pengenalan Generic

**Generic** adalah kemampuan memberi *parameter tipe* pada class, interface, atau function. Jika parameter biasa mengisi **nilai**, parameter tipe mengisi **tipe data**.

## Tanpa Generic

Supaya sebuah class bisa menyimpan data apa saja, kita bisa memakai `Any`:

```kotlin
class Box(val content: Any)

fun main() {
    val box = Box("Tempe Mendoan")
    val content = box.content as String // harus di-cast manual
    println(content.length)

    val wrong = Box(100)
    println(wrong.content as String) // lolos compiler, gagal saat dijalankan
}
```

Output:

```text
13
Exception in thread "main" java.lang.ClassCastException: class java.lang.Integer cannot be cast to class java.lang.String
```

Kesalahan baru ketahuan ketika program berjalan, berupa `ClassCastException`.

## Dengan Generic

```kotlin
class Box<T>(val content: T)

fun main() {
    val food = Box("Tempe Mendoan")
    val total = Box(100)

    println(food.content.length)
    println(total.content + 1)
}
```

Output:

```text
13
101
```

`T` diganti dengan tipe yang sesuai: `food` bertipe `Box<String>` dan `total` bertipe `Box<Int>`.

```mermaid
flowchart TD
    A["Box#lt;T#gt;<br/>satu cetakan"] -->|"T = String"| B["Box#lt;String#gt;<br/>berisi Tempe Mendoan"]
    A -->|"T = Int"| C["Box#lt;Int#gt;<br/>berisi 100"]
```

Ibarat satu cetakan kue: bentuknya sama, isiannya ditentukan saat dipakai.

## Manfaat Generic

- Kesalahan tipe ditolak saat kompilasi, bukan saat program berjalan.
- Tidak perlu mengecek dan meng-cast tipe secara manual.
- Satu kode bisa dipakai untuk banyak tipe data.

Sebenarnya Anda sudah sering memakainya, misalnya `List<String>` dan `Map<String, Int>` pada [Collection](../kotlin-dasar/43-collection.md).
