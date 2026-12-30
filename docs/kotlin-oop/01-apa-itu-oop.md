# Apa itu OOP?

**Object Oriented Programming** (OOP) adalah cara menyusun program di mana data dan perilakunya disatukan dalam sebuah **object**. Program kemudian dibangun dari object yang saling bekerja sama.

Dua istilah yang wajib dipahami lebih dulu adalah class dan object.

## Class

Class adalah cetakan. Di dalamnya ditentukan data apa yang dimiliki dan apa yang bisa dilakukan, tetapi belum ada data nyatanya.

## Object

Object adalah hasil cetakan. Satu class dapat menghasilkan object sebanyak yang dibutuhkan, dan setiap object memiliki datanya sendiri.

```mermaid
flowchart LR
    A["class Person (cetakan)"] --> B["Bambang Gorengan"]
    A --> C["Siti Kerupuk"]
    A --> D["Joko Sandal"]
```

## Isi Sebuah Object

| Bagian | Keterangan | Contoh pada `Person` |
|---|---|---|
| Properties | Data yang dimiliki object | nama, umur |
| Function | Hal yang bisa dilakukan object | menyapa, berlari |

Properties sering juga disebut *field* atau *attribute*, sedangkan function di dalam class sering disebut *method* atau *behavior*.

!!! info "Semua data di Kotlin adalah object"
    `Int`, `Boolean`, `Char`, dan `String` juga object. Itulah sebabnya kita bisa menulis `10.toString()` atau `"halo".uppercase()`.

## Mengapa OOP?

- **Rapi**: data dan function yang berhubungan berada di satu tempat.
- **Dapat dipakai ulang**: satu class dipakai untuk membuat banyak object.
- **Mudah dikembangkan**: class baru dapat dibuat dari class yang sudah ada.
