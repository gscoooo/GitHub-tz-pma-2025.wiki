# Wiki: Aplikace "Přání Ježíškovi"

Vítejte na wiki stránce naší jednoduché aplikace pro správu vánočních přání. Cílem tohoto dokumentu je podrobně vysvětlit, jak je aplikace postavena, jaké technologie využívá a co dělají jednotlivé části kódu.

## 1. Co aplikace dělá?

Aplikace má dvě základní obrazovky:

**1.Seznam přání:** Zobrazí všechna přání, která jste přidali.
**2.Přidat přání:** Umožní vám napsat a uložit nové přání.

Data (přání) se trvale ukládají do paměti telefonu, takže po opětovném spuštění aplikace o ně nepřijdete.

## 2. Použité technologie a koncepty

Než se ponoříme do kódu, pojďme si vysvětlit klíčové koncepty, na kterých je aplikace postavena.
- Single-Activity Architecture (Architektura s jednou aktivitou): Aplikace má pouze jednu "hlavní" aktivitu (MainActivity) a veškerý obsah (obrazovky) se zobrazuje uvnitř ní pomocí tzv. Fragmentů. Je to moderní a doporučený přístup.

- Fragmenty: Představte si je jako znovupoužitelné části uživatelského rozhraní. Každá naše obrazovka je jeden Fragment.•Navigation Component: Knihovna od Googlu, která zjednodušuje přecházení mezi fragmenty. Vizuálně si "nakreslíme" mapu aplikace a pak už jen říkáme "přejdi z bodu A do bodu B".

- View Binding: Moderní a bezpečný způsob, jak v Kotlin kódu přistupovat k prvkům v XML layoutu (tlačítkům, textovým polím atd.). Nahrazuje starší a méně bezpečný findViewById.•DataStore s Protocol Buffers (Protobuf): Moderní způsob ukládání dat.

* - DataStore: Knihovna pro asynchronní (neblokující) ukládání malého množství dat.

* - Protobuf: Formát pro strukturovaná data. Je rychlejší a efektivnější než starší formáty jako JSON nebo XML.

- Coroutines (Korutiny): Nástroj pro zjednodušení asynchronního programování. Ukládání dat na disk je operace, která může chvíli trvat. Aby nám "nezamrzla" aplikace, musíme ji provést na pozadí, a korutiny nám to výrazně usnadňují.

## 3. Průvodce kódem

### 3.1. MainActivity.kt - Vstupní brána aplikace

Toto je první a jediná aktivita, která se spustí. Jejím úkolem je připravit "jeviště" pro naše fragmenty.

// soubor: app/src/main/java/com/example/myapp017vanocni/MainActivity.kt

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // 1. Nastavíme Toolbar jako hlavní horní lištu (ActionBar).
        setSupportActionBar(binding.toolbar)

        // 2. Najdeme kontejner pro fragmenty (NavHostFragment).
        val navHostFragment =
            supportFragmentManager.findFragmentById(R.id.nav_host_fragment) as NavHostFragment
        val navController = navHostFragment.navController

        // 3. Propojíme horní lištu s navigací.
        setupActionBarWithNavController(navController)
    }

    // 4. Zajistíme funkčnost šipky "zpět" v horní liště.
    override fun onSupportNavigateUp(): Boolean {
        val navHostFragment =
            supportFragmentManager.findFragmentById(R.id.nav_host_fragment) as NavHostFragment
        val navController = navHostFragment.navController
        return navController.navigateUp() || super.onSupportNavigateUp()
    }
}