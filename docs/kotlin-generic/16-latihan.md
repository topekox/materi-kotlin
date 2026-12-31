# Latihan

Kerjakan sendiri terlebih dahulu, lalu buka jawabannya untuk membandingkan.

## 1. Lumbung Desa

Buat class generic `Barn<T>` dengan function `store(item)`, `takeOut()` yang mengambil data terakhir atau `null` jika kosong, dan properties `size`.

Materi: generic class.

??? example "Jawaban"

    ```kotlin
    class Barn<T> {
        private val items = mutableListOf<T>()

        val size: Int
            get() = items.size

        fun store(item: T) {
            items.add(item)
        }

        fun takeOut(): T? = items.removeLastOrNull()
    }

    fun main() {
        val barn = Barn<String>()
        barn.store("Padi")
        barn.store("Jagung")

        println(barn.takeOut())
        println(barn.size)
    }
    ```

    Output:

    ```text
    Jagung
    1
    ```

## 2. Tukar Tempat

Buat generic function `swap` yang menukar dua data di dalam `MutableList`.

Materi: generic function.

??? example "Jawaban"

    ```kotlin
    fun <T> swap(items: MutableList<T>, first: Int, second: Int) {
        val temp = items[first]
        items[first] = items[second]
        items[second] = temp
    }

    fun main() {
        val queue = mutableListOf("Paijo", "Painem", "Paimin")
        swap(queue, 0, 2)
        println(queue)
    }
    ```

    Output:

    ```text
    [Paimin, Painem, Paijo]
    ```

## 3. Total Timbangan

Buat function `total` yang menjumlahkan list berisi angka apa saja, baik `Int` maupun `Double`.

Materi: generic constraint.

??? example "Jawaban"

    ```kotlin
    fun <T : Number> total(values: List<T>): Double = values.sumOf { it.toDouble() }

    fun main() {
        println(total(listOf(10, 20, 30)))
        println(total(listOf(1.5, 2.5)))
    }
    ```

    Output:

    ```text
    60.0
    4.0
    ```

## 4. Umur Tidak Boleh Negatif

Buat delegate `NonNegative` untuk properties `var` bertipe `Int`. Nilai negatif diabaikan.

Materi: `ReadWriteProperty`.

??? example "Jawaban"

    ```kotlin
    import kotlin.properties.ReadWriteProperty
    import kotlin.reflect.KProperty

    class NonNegative : ReadWriteProperty<Any?, Int> {
        private var value = 0

        override fun getValue(thisRef: Any?, property: KProperty<*>): Int = value

        override fun setValue(thisRef: Any?, property: KProperty<*>, value: Int) {
            if (value >= 0) this.value = value
        }
    }

    class Goat {
        var age: Int by NonNegative()
    }

    fun main() {
        val goat = Goat()
        goat.age = 2
        goat.age = -5
        println(goat.age)
    }
    ```

    Output:

    ```text
    2
    ```
