# Thread Utama

Saat program Kotlin di JVM dijalankan, ia berjalan di satu thread bernama **main**.

```kotlin
fun main() {
    println("Berjalan di thread: ${Thread.currentThread().name}")
}
```

Hasilnya:

```text
Berjalan di thread: main
```

JUnit dan Android juga menjalankan kode di thread tertentu milik mereka.
