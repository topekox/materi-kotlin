# Supervisor Job

Pada `Job` biasa, kegagalan satu anak membatalkan induk dan semua saudaranya.

```mermaid
flowchart TD
    subgraph S["SupervisorJob"]
        P2["Induk: jalan"] --> A2["Anak gagal"]
        P2 --> B2["Saudara: jalan"]
    end
    subgraph J["Job"]
        P1["Induk: batal"] --> A1["Anak gagal"]
        P1 --> B1["Saudara: batal"]
    end
```

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking<Unit> {
    val handler = CoroutineExceptionHandler { _, error ->
        println("Gagal: ${error.message}")
    }

    for ((label, job) in listOf("Job" to Job(), "SupervisorJob" to SupervisorJob())) {
        println("== $label")
        val scope = CoroutineScope(Dispatchers.Default + job + handler)

        val first = scope.launch {
            delay(100)
            throw IllegalStateException("panci bocor")
        }
        val second = scope.launch {
            delay(300)
            println("Saudara tetap selesai")
        }

        joinAll(first, second)
        println("Scope aktif? ${scope.isActive}")
    }
}
```

Hasilnya:

```text
== Job
Gagal: panci bocor
Scope aktif? false
== SupervisorJob
Gagal: panci bocor
Saudara tetap selesai
Scope aktif? true
```
