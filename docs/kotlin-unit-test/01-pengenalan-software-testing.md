# Pengenalan Software Testing

**Software testing** bertujuan memastikan kualitas kode dan aplikasi kita baik. Ilmunya luas, dan bab ini berfokus pada **unit test**.

## Test Pyramid

```mermaid
flowchart TD
    A["UI / End to End Test<br/>sedikit, lambat"] --> B["Service / Integration Test<br/>sedang"]
    B --> C["Unit Test<br/>banyak, cepat"]
```

| Jenis | Yang diuji |
|---|---|
| UI / End to End | Aplikasi dari sisi pengguna, seluruh bagian ikut berjalan |
| Service / Integration | Gabungan beberapa bagian, misalnya service dengan database |
| Unit | Bagian terkecil, biasanya satu function |

## Unit Test

- Menguji bagian kode terkecil.
- Dibuat kecil dan cepat.
- Sering kali lebih panjang daripada kode aslinya, karena banyak skenario yang dicoba.

Contoh: sebelum Paijo membuka warung, ia mengecek timbangannya dulu. Satu alat, satu pengecekan, hasilnya jelas: cocok atau tidak.

## Di Mana Unit Test Berada?

Aplikasi biasanya tersusun dari beberapa lapisan:

```mermaid
flowchart LR
    U["Pengguna"] --> C["Controller"] --> S["Service"] --> R["Repository"] --> D[("Database")]
```

Unit test menguji **satu** lapisan saja, misalnya `Service`. Lapisan yang dibutuhkannya diganti tiruan, seperti dibahas di [Pengenalan Mocking](22-pengenalan-mocking.md).
