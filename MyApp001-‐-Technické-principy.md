# Technické principy
Zde jsou vysvětleny klíčové části kódu a principy, na kterých aplikace stojí.

A. View Binding (Nahrazení findViewById)

ViewBinding zjednodušuje práci s UI komponentami. Místo manuálního hledání každého prvku pomocí findViewById nám ViewBinding vygeneruje třídu, která obsahuje přímé reference na všechny komponenty s definovaným android:id.

- Aktivace v build.gradle.kts:
    
<img width="222" height="152" alt="Snímek obrazovky 2025-12-31 v 14 43 09" src="https://github.com/user-attachments/assets/24ca27de-411b-4b29-ab56-105c829b3475" />


