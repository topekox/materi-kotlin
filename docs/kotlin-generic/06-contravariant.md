# Contravariant

**Contravariant** adalah kebalikan covariant: `Judge<Any>` boleh dipakai sebagai `Judge<String>`. Tandai parameter tipe dengan `in`:

```kotlin
class Judge<in T> {
    fun comment(value: T) {
        println("Menurut Pak RT, $value itu enak")
    }
}

fun main() {
    val anyJudge: Judge<Any> = Judge()
    val textJudge: Judge<String> = anyJudge

    textJudge.comment("sambal terasi")
}
```

Output:

```text
Menurut Pak RT, sambal terasi itu enak
```

Ini masuk akal: juri yang bisa menilai **apa saja** pasti bisa menilai `String`.

```mermaid
flowchart TB
    subgraph tipe [Tipe isi]
        direction LR
        S["String"] -->|"bisa menjadi"| A["Any"]
    end
    subgraph juri [Judge dengan in]
        direction RL
        JA["Judge#lt;Any#gt;"] -->|"bisa menjadi"| JS["Judge#lt;String#gt;"]
    end
    tipe ~~~ juri
```

Dengan `in`, arah panah `Judge` **berlawanan** dengan tipe isinya.

## Syaratnya: Hanya Masuk

Dengan `in`, `T` hanya boleh **dimasukkan** sebagai parameter function, tidak boleh menjadi return type:

```kotlin
class Judge<in T>(private val favorite: Any) {
    fun comment(value: T) = println(value)

    fun getFavorite(): T = favorite as T // error
}
```

## Ringkasan Variance

| Jenis | Kata kunci | Boleh dipakai sebagai | `T` berperan sebagai |
|---|---|---|---|
| Invariant | tidak ada | tipe yang sama persis | masuk dan keluar |
| Covariant | `out` | `Box<String>` menjadi `Box<Any>` | keluar saja |
| Contravariant | `in` | `Box<Any>` menjadi `Box<String>` | masuk saja |
