# Test Berdasarkan Kondisi

JUnit punya anotasi siap pakai untuk kondisi umum:

| Kondisi | Anotasi |
|---|---|
| Sistem operasi | `@EnabledOnOs`, `@DisabledOnOs` |
| Versi Java | `@EnabledOnJre`, `@DisabledOnJre`, `@EnabledForJreRange`, `@DisabledForJreRange` |
| System property | `@EnabledIfSystemProperty`, `@DisabledIfSystemProperty` |
| Environment variable | `@EnabledIfEnvironmentVariable`, `@DisabledIfEnvironmentVariable` |

```kotlin
package desa.warung

import org.junit.jupiter.api.Test
import org.junit.jupiter.api.condition.DisabledOnOs
import org.junit.jupiter.api.condition.EnabledForJreRange
import org.junit.jupiter.api.condition.EnabledIfEnvironmentVariable
import org.junit.jupiter.api.condition.EnabledIfSystemProperty
import org.junit.jupiter.api.condition.EnabledOnJre
import org.junit.jupiter.api.condition.EnabledOnOs
import org.junit.jupiter.api.condition.JRE
import org.junit.jupiter.api.condition.OS

class ConditionTest {
    @Test
    @EnabledOnOs(OS.WINDOWS, OS.LINUX)
    fun onWindowsOrLinux() {
    }

    @Test
    @DisabledOnOs(OS.WINDOWS)
    fun notOnWindows() {
    }

    @Test
    @EnabledOnJre(JRE.JAVA_21)
    fun onlyOnJava21() {
    }

    @Test
    @EnabledForJreRange(min = JRE.JAVA_17, max = JRE.JAVA_25)
    fun onJava17To25() {
    }

    @Test
    @EnabledIfSystemProperty(named = "java.vendor", matches = "Oracle.*")
    fun onlyOnOracle() {
    }

    @Test
    @EnabledIfEnvironmentVariable(named = "PROFILE", matches = "DEV")
    fun onlyOnDev() {
    }
}
```

Hasil di Windows dengan JDK 21 (di komputer lain bisa berbeda):

```text
ConditionTest > notOnWindows() SKIPPED

ConditionTest > onlyOnJava21() PASSED

ConditionTest > onlyOnOracle() SKIPPED

ConditionTest > onlyOnDev() SKIPPED

ConditionTest > onWindowsOrLinux() PASSED

ConditionTest > onJava17To25() PASSED
```

Nilai `matches` berupa *regular expression*. Test yang kondisinya tidak cocok dilewati.

## Kebalikannya: Disabled

```kotlin
package desa.warung

import org.junit.jupiter.api.Test
import org.junit.jupiter.api.condition.DisabledForJreRange
import org.junit.jupiter.api.condition.DisabledIfEnvironmentVariable
import org.junit.jupiter.api.condition.DisabledIfSystemProperty
import org.junit.jupiter.api.condition.DisabledOnJre
import org.junit.jupiter.api.condition.JRE

class DisabledConditionTest {
    @Test
    @DisabledOnJre(JRE.JAVA_17)
    fun notOnJava17() {
    }

    @Test
    @DisabledForJreRange(min = JRE.JAVA_22, max = JRE.JAVA_25)
    fun notOnJava22To25() {
    }

    @Test
    @DisabledIfSystemProperty(named = "java.vendor", matches = "Oracle.*")
    fun notOnOracle() {
    }

    @Test
    @DisabledIfEnvironmentVariable(named = "PROFILE", matches = "DEV")
    fun notOnDev() {
    }
}
```

Hasil di Windows dengan JDK 21 tanpa `PROFILE`:

```text
DisabledConditionTest > notOnJava22To25() PASSED

DisabledConditionTest > notOnDev() PASSED

DisabledConditionTest > notOnJava17() PASSED

DisabledConditionTest > notOnOracle() PASSED
```

## System Property dari Gradle

Kita bisa mengirim system property sendiri lewat `app/build.gradle.kts`:

```kotlin
tasks.test {
    systemProperty("warung.mode", "latihan")
}
```

Anotasi kondisi boleh ditulis lebih dari satu kali. Test berikut berjalan hanya jika **semua** syarat terpenuhi:

```kotlin
package desa.warung

import org.junit.jupiter.api.Test
import org.junit.jupiter.api.condition.EnabledIfSystemProperty

class PracticeModeTest {
    @Test
    @EnabledIfSystemProperty(named = "warung.mode", matches = "latihan")
    @EnabledIfSystemProperty(named = "java.version", matches = "21.*")
    fun practiceOnJava21() = println("Mode latihan")
}
```

Hasilnya:

```text
PracticeModeTest > practiceOnJava21() STANDARD_OUT
    Mode latihan

PracticeModeTest > practiceOnJava21() PASSED
```
