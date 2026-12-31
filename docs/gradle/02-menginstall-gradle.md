# Menginstall Gradle

## Syarat

Gradle 9 membutuhkan **JDK 17 atau lebih baru**. Cek dengan:

```bash
java -version
```

## Cara Install

=== "Windows"

    Memakai [Scoop](https://scoop.sh/):

    ```powershell
    scoop install gradle
    ```

    Atau manual: unduh *binary-only* dari [halaman rilis Gradle](https://gradle.org/releases/), ekstrak misalnya ke `C:\Gradle`, lalu tambahkan folder `bin`-nya ke `Path` pada *Environment Variables*.

=== "macOS"

    ```bash
    brew install gradle
    ```

=== "Linux"

    Memakai [SDKMAN!](https://sdkman.io/):

    ```bash
    sdk install gradle
    ```

## Cek Instalasi

Buka terminal **baru**, lalu jalankan:

```bash
gradle --version
```

Jika versinya tampil, Gradle siap dipakai.

!!! tip "Gradle Wrapper"
    Project Gradle membawa file `gradlew` dan `gradlew.bat`. Keduanya menjalankan Gradle dengan versi yang sudah ditentukan project, dan mengunduhnya jika belum ada. Untuk project yang sudah jadi, Anda tidak perlu menginstall Gradle sendiri.
