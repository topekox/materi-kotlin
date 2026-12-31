# Pengenalan Parallel Programming

**Parallel programming** memecah masalah menjadi bagian kecil yang dikerjakan **pada waktu yang sama**, memanfaatkan prosesor multicore.

```mermaid
flowchart LR
    subgraph P["Paralel"]
        direction TB
        K1["Koki Paijo: sate"]
        K2["Koki Bejo: soto"]
        K3["Koki Tumini: es teh"]
    end
```

Contoh lain: beberapa aplikasi berjalan sekaligus, atau tiap teller bank melayani nasabahnya masing-masing.

## Process dan Thread

| Process | Thread |
|---|---|
| Sebuah program yang berjalan | Bagian dari process |
| Memakai memory besar | Memakai memory lebih kecil |
| Terisolasi dari process lain | Berbagi memory dalam satu process |
| Lambat dibuat dan dihentikan | Cepat dibuat dan dihentikan |
