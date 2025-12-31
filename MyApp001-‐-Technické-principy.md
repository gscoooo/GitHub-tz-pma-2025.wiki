# Technické principy
Zde jsou vysvětleny klíčové části kódu a principy, na kterých aplikace stojí.

A. View Binding (Nahrazení findViewById)

ViewBinding zjednodušuje práci s UI komponentami. Místo manuálního hledání každého prvku pomocí findViewById nám ViewBinding vygeneruje třídu, která obsahuje přímé reference na všechny komponenty s definovaným android:id.

- Aktivace v build.gradle.kts:
    `android {`
        `// ...`
        `buildFeatures {`
            `viewBinding = true`
        `}`
    `}`
    