# Pengenalan Concurrency Programming

**Parallel** mengerjakan banyak hal pada waktu yang sama. **Concurrency** mengerjakan banyak hal **bergantian**, sehingga cukup dengan sedikit thread.

```mermaid
flowchart LR
    A["Makan"] --> B["Ngobrol"] --> C["Minum"] --> D["Makan lagi"]
```

Di warung, Neng Euis bisa makan, mengobrol, dan minum bergantian, tetapi hanya satu hal pada satu saat.

## CPU-bound dan I/O-bound

| Jenis | Bergantung pada | Contoh | Lebih cocok |
|---|---|---|---|
| CPU-bound | Kecepatan prosesor | Perhitungan berat, machine learning | Parallel |
| I/O-bound | Menunggu data | Database, file, jaringan | Concurrency |

Aplikasi I/O-bound sering hanya menunggu. Waktu menunggu itu bisa dipakai mengerjakan hal lain.
