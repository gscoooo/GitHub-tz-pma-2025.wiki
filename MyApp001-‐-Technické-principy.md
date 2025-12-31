# Technické principy
Zde jsou vysvětleny klíčové části kódu a principy, na kterých aplikace stojí.

## A. View Binding (Nahrazení findViewById)

ViewBinding zjednodušuje práci s UI komponentami. Místo manuálního hledání každého prvku pomocí findViewById nám ViewBinding vygeneruje třídu, která obsahuje přímé reference na všechny komponenty s definovaným android:id.

### - Aktivace v build.gradle.kts:
    
<img width="215" height="100" alt="Snímek obrazovky 2025-12-31 v 14 43 45" src="https://github.com/user-attachments/assets/1d3930ff-4e77-4ab9-a18d-4c82ee201c30" />

### - Použití v MainActivity.kt:

<img width="538" height="224" alt="Snímek obrazovky 2025-12-31 v 14 44 17" src="https://github.com/user-attachments/assets/6db488f7-38ce-4852-964a-e99ec94c612c" />

## B. Reakce na události (Listenery)
Aplikace reaguje na akce uživatele pomocí "posluchačů událostí".
- Kliknutí na tlačítko (Button): setOnClickListener provede kód uvnitř bloku pokaždé, když uživatel klikne na tlačítko.

<img width="362" height="74" alt="Snímek obrazovky 2025-12-31 v 14 44 52" src="https://github.com/user-attachments/assets/86ce08ac-a60c-473b-8971-11f684330b86" />

- Změna výběru v RadioGroup: setOnCheckedChangeListener se spustí pokaždé, když uživatel vybere jiný RadioButton ve skupině.

<img width="541" height="56" alt="Snímek obrazovky 2025-12-31 v 14 45 19" src="https://github.com/user-attachments/assets/145b8126-6faa-49d8-8f30-48d42b95eda3" />

## C. Zobrazení notifikací (Toast a Snackbar)
Pro krátká sdělení uživateli používáme dvě různé komponenty.
- Toast: Jednoduchá, krátce viditelná zpráva, která se vznáší nad obsahem a neumožňuje interakci.

<img width="473" height="52" alt="Snímek obrazovky 2025-12-31 v 14 45 50" src="https://github.com/user-attachments/assets/7ab802ed-0849-409c-8d5e-2038464cfde0" />

- Snackbar: Zobrazí se u spodního okraje obrazovky a může obsahovat i akční tlačítko (např. "Zavřít" nebo "Zpět").

<img width="494" height="121" alt="Snímek obrazovky 2025-12-31 v 14 46 14" src="https://github.com/user-attachments/assets/d8b451de-94ff-40c1-8344-9bb5ed814767" />

## D. Přechod mezi obrazovkami (Activities a Intent)
Pro přechod z hlavní obrazovky na hru používáme Intent.
- Intent popisuje "záměr" něco udělat – v tomto případě spustit jinou aktivitu (GameActivity).

<img width="438" height="110" alt="Snímek obrazovky 2025-12-31 v 14 46 55" src="https://github.com/user-attachments/assets/3ba2397c-8eb5-49e6-aec4-b0ad19b2eeaa" />

- Registrace aktivity v AndroidManifest.xml: Každá aktivita musí být deklarována v manifestu, aby o ní systém Android věděl. Bez toho by aplikace při pokusu o spuštění aktivity spadla.

<img width="570" height="212" alt="Snímek obrazovky 2025-12-31 v 14 47 19" src="https://github.com/user-attachments/assets/c268f560-209c-4b49-a107-c72161994426" />
