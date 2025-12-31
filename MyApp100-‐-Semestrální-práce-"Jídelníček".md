# Logika aplikace

## 1. Struktura a architektura

- **Jedna Aktivita, Více Fragmentů: **
Aplikace používá moderní "Single-Activity Architecture". To znamená, že máme pouze jednu hlavní MainActivity a všechny jednotlivé obrazovky (WelcomeFragment, MainFragment, AddFoodFragment) jsou tzv. Fragmenty, které se vyměňují v jednom kontejneru uvnitř této aktivity. Je to efektivní a doporučený přístup.•Navigation Component: Pro navigaci (přechody) mezi těmito fragmenty se využívá knihovna Navigation Component.

- Všechny obrazovky a přechody mezi nimi jsou vizuálně definovány v souboru navigation/nav_graph.xml.

- To nám dává přehlednou mapu aplikace a zjednodušuje logiku přechodů. Například šipka zpět a názvy v horní liště fungují téměř automaticky.

## 2. Ukládání Uživatelských Nastavení (Jméno a Cíl)

- Proč SharedPreferences? Pro uložení jednoduchých dat, jako je jméno uživatele a jeho denní cíl kalorií, používáme SharedPreferences. Je to ideální nástroj pro malé množství dat typu "klíč-hodnota" (např. klíč: "user_name", hodnota: "Michal"). Je to mnohem jednodušší a rychlejší než na takto malá data používat celou databázi.

- Logika "Prvního Spuštění":

1.Když se aplikace spustí, WelcomeFragment se jako první pokusí načíst jméno z SharedPreferences.

2.Pokud jméno nenajde (při prvním spuštění nebo po resetu), zobrazí se formulář pro zadání. Po uložení se data zapíší do SharedPreferences a dojde k přechodu na hlavní obrazovku.

3.Pokud jméno najde, okamžitě přeskočí na hlavní obrazovku, aniž by se formulář vůbec zobrazil.

- Logika "Resetu": Tlačítko v menu na hlavní obrazovce zavolá metodu ve ViewModelu, která jednoduše smaže všechna data z SharedPreferences. Tím se aplikace při příštím startu (nebo po okamžitém přechodu) chová zase jako při prvním spuštění.

Tento reaktivní přístup je moderní a efektivní, protože se překresluje jen to, co se opravdu změnilo.

4. Ukládání Dat do Databáze (Room)•Knihovna Room: Pro ukládání seznamu jídel používáme knihovnu Room. Je to vrstva nad standardní SQLite databází v Androidu, která vše masivně zjednodušuje.

**Klíčové součásti Room:**

- Entity (FoodItem.kt): Jednoduchá datová třída, která definuje, jak vypadá tabulka v databázi (jaké má sloupce).

- DAO (FoodItemDao.kt): "Data Access Object". Rozhraní, kde definujeme, jaké operace chceme s databází dělat (vlož, smaž, získej vše). Nemusíme psát SQL kód (až na výjimky u složitějších dotazů), Room ho vygeneruje za nás.

- Database (AppDatabase.kt): Hlavní třída, která to vše spojuje dohromady.

- Proč Korutiny (Coroutines)? Databázové operace mohou trvat déle. Aby neblokovaly uživatelské rozhraní (což by způsobilo "zamrznutí" aplikace), spouštíme je na pozadí pomocí Kotlin Coroutines. ViewModelScope nám zaručuje, že tyto operace jsou bezpečně spravovány a automaticky zrušeny, pokud už nejsou potřeba.