# Wiki: Aplikace "Přání Ježíškovi"

Vítejte na wiki stránce naší jednoduché aplikace pro správu vánočních přání. Cílem tohoto dokumentu je podrobně vysvětlit, jak je aplikace postavena, jaké technologie využívá a co dělají jednotlivé části kódu.

## 1. Co aplikace dělá?

Aplikace má dvě základní obrazovky:

**1. Seznam přání:** Zobrazí všechna přání, která jste přidali.

**2. Přidat přání:** Umožní vám napsat a uložit nové přání.

Data (přání) se trvale ukládají do paměti telefonu, takže po opětovném spuštění aplikace o ně nepřijdete.

## 2. Použité technologie a koncepty

Než se ponoříme do kódu, pojďme si vysvětlit klíčové koncepty, na kterých je aplikace postavena.
- Single-Activity Architecture (Architektura s jednou aktivitou): Aplikace má pouze jednu "hlavní" aktivitu (MainActivity) a veškerý obsah (obrazovky) se zobrazuje uvnitř ní pomocí tzv. Fragmentů. Je to moderní a doporučený přístup.

- Fragmenty: Představte si je jako znovupoužitelné části uživatelského rozhraní. Každá naše obrazovka je jeden Fragment.•Navigation Component: Knihovna od Googlu, která zjednodušuje přecházení mezi fragmenty. Vizuálně si "nakreslíme" mapu aplikace a pak už jen říkáme "přejdi z bodu A do bodu B".

- View Binding: Moderní a bezpečný způsob, jak v Kotlin kódu přistupovat k prvkům v XML layoutu (tlačítkům, textovým polím atd.). Nahrazuje starší a méně bezpečný findViewById.•DataStore s Protocol Buffers (Protobuf): Moderní způsob ukládání dat.

     - DataStore: Knihovna pro asynchronní (neblokující) ukládání malého množství dat.

     - Protobuf: Formát pro strukturovaná data. Je rychlejší a efektivnější než starší formáty jako JSON nebo XML.

- Coroutines (Korutiny): Nástroj pro zjednodušení asynchronního programování. Ukládání dat na disk je operace, která může chvíli trvat. Aby nám "nezamrzla" aplikace, musíme ji provést na pozadí, a korutiny nám to výrazně usnadňují.

## 3. Průvodce kódem

### 3.1. MainActivity.kt - Vstupní brána aplikace

Toto je první a jediná aktivita, která se spustí. Jejím úkolem je připravit "jeviště" pro naše fragmenty.

   // soubor: app/src/main/java/com/example/myapp017vanocni/MainActivity.kt


```Kotlin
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
    }}
```


**Co se zde děje:**

**1.Nastavení lišty:** Řekneme aktivitě, aby jako svou horní lištu (ActionBar) používala Toolbar z našeho XML layoutu.

**2.Nalezení "mozku" navigace:** Najdeme si NavHostFragment, což je speciální komponenta, která spravuje zobrazování fragmentů, a získáme z ní NavController. Ten je hlavním mozkem navigace.

**3.Propojení:** Propojíme lištu s NavController. Díky tomu se v liště automaticky zobrazí název aktuální obrazovky a šipka zpět.

**4.Funkce šipky zpět:** Zajistíme, aby kliknutí na šipku zpět v liště provedlo navigaci na předchozí obrazovku.


### 3.2. nav_graph.xml - Mapa aplikace

Tento soubor vizuálně popisuje všechny obrazovky (fragmenty) a cesty (akce) mezi nimi.

```XML
<!-- soubor: app/src/main/res/navigation/nav_graph.xml -->
<navigation ...
    app:startDestination="@id/wishListFragment">
    <!-- Definice první obrazovky -->
    <fragment
        android:id="@+id/wishListFragment"
        android:name="com.example.myapp017vanocni.WishListFragment"
        android:label="Přání Ježíškovi" >
        <!-- Definice přechodu z první na druhou obrazovku -->
        <action
            android:id="@+id/action_wishListFragment_to_addWishFragment"
            app:destination="@id/addWishFragment" />
    </fragment>

    <!-- Definice druhé obrazovky -->
    <fragment
        android:id="@+id/addWishFragment"
        android:name="com.example.myapp017vanocni.AddWishFragment"
        android:label="Přidat přání" />
</navigation>
```


**app:startDestination: **Určuje, která obrazovka se zobrazí jako první po spuštění.
**<fragment>:** Definuje jednu obrazovku. Atribut android:label určuje text, který se zobrazí v horní liště.
**<action>: **Definuje možný přechod. Zde říkáme, že z wishListFragment je možné se dostat na addWishFragment.

### 3.3. WishListFragment.kt - Obrazovka se seznamem přání

Toto je kód pro naši hlavní obrazovku.

```Kotlin
// soubor: app/src/main/java/com/example/myapp017vanocni/WishListFragment.kt
class WishListFragment : Fragment() {
    // ... proměnné pro View Binding ...
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        // 1. Bezpečné a efektivní spuštění sběru dat
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                // 2. Začneme poslouchat změny v DataStore
                requireContext().wishListStore.data
                    .catch { exception -> /* ... ošetření chyb ... */ }
                    .collect { wishList ->
                        // 3. Tento blok se zavolá vždy, když se data změní
                        if (wishList.wishesList.isEmpty()) {
                            binding.wishesText.text = "Zatím žádná přání."
                        } else {
                            binding.wishesText.text = wishList.wishesList.joinToString("\n- ", "- ")
                        }
                    }
            }
        }

        // 4. Nastavení listeneru na tlačítko
        binding.addWishButton.setOnClickListener {
            findNavController().navigate(R.id.action_wishListFragment_to_addWishFragment)
        }
    }
    // ...
}
```

**Co se zde děje:**

**1.repeatOnLifecycle: **Toto je moderní a bezpečný způsob, jak spouštět kód, který pracuje s daty. Zaručí, že se data načítají jen tehdy, když je obrazovka viditelná, a že se kód pro zobrazení dat spustí na správném (hlavním) vlákně.

**2.wishListStore.data:** Začneme "poslouchat" proud dat z našeho DataStore.

**3.collect:** Tento blok kódu se provede pokaždé, když DataStore ohlásí změnu (a také poprvé při spuštění). Zde vezmeme seznam přání a zobrazíme ho v TextView.

**4.setOnClickListener:** Po kliknutí na plovoucí tlačítko zavoláme navigate a pomocí ID akce z nav_graph.xml přejdeme na obrazovku pro přidání přání.



### 3.4. AddWishFragment.kt - Obrazovka pro přidání přání

Zde uživatel napíše své přání a uloží ho.

```Kotlin
// soubor: app/src/main/java/com/example/myapp017vanocni/AddWishFragment.kt
class AddWishFragment : Fragment() {
    // ... proměnné pro View Binding ...

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        binding.saveButton.setOnClickListener {
            val wishText = binding.wishInput.text.toString()

            if (wishText.isNotBlank()) {
                // 1. Spustíme korutinu pro uložení
                lifecycleScope.launch {
                    // 2. Aktualizujeme data v DataStore
                    requireContext().wishListStore.updateData {
                        it.toBuilder().addWishes(wishText).build()
                    }
                    // 3. Vrátíme se na předchozí obrazovku
                    findNavController().popBackStack()
                }
            }
        }
    }
    // ...
}
```

**Co se zde děje:**

**1.lifecycleScope.launch:** Protože ukládání dat je operace, která nesmí blokovat UI, spouštíme ji v korutině na pozadí.

**2.updateData: **Toto je hlavní metoda pro změnu dat v DataStore. Funguje transakčně: vezme aktuální stav (it), vytvoří jeho modifikovatelnou kopii (toBuilder), přidá nové přání (addWishes) a vytvoří finální novou verzi (build), která se uloží.

**3.popBackStack:** Po uložení se vrátíme na předchozí obrazovku v navigačním grafu, což je náš seznam přání.



### 3.5. Soubory pro ukládání dat (DataStore & Protobuf)

Tyto tři soubory společně tvoří náš systém pro ukládání dat.

**1.wish_list.proto (Definice struktury)**

```Kotlin
    // soubor: app/src/main/proto/wish_list.proto
    syntax = "proto3";
    // ...
    message WishList {
      repeated string wishes = 1;
    }
```

Zde jednoduše říkáme, že budeme ukládat objekt WishList, který v sobě obsahuje opakující se (seznam) textových řetězců (string) s názvem wishes.

**2.WishListSerializer.kt (Překladač)** Tento objekt říká DataStore, jak má náš WishList objekt převést na bajty pro uložení do souboru a naopak. Je to technický "lepicí kód", který zajišťuje komunikaci mezi naším Kotlin objektem a souborem na disku.

**3.AppDataStore.kt (Instance DataStore)**

```Kotlin
    // soubor: app/src/main/java/com/example/myapp017vanocni/AppDataStore.kt
    
    // Vytvoří jedinou instanci DataStore pro celou aplikaci
    val Context.wishListStore: DataStore<WishList> by dataStore(
        fileName = "wish_list.pb",
        serializer = WishListSerializer
    )
```    

Toto je klíčový soubor, který vytváří jedinou instanci (singleton) našeho DataStore. Tím, že je definována na jednom místě, máme jistotu, že všechny části aplikace přistupují ke stejnému souboru (wish_list.pb) a používají stejný "překladač" (WishListSerializer).

## 4. Shrnutí

Aplikace "Přání Ježíškovi" je postavena na moderních principech vývoje pro Android. Využívá architekturu s jednou aktivitou, navigaci mezi obrazovkami řeší pomocí Navigation Component a pro trvalé uložení dat slouží DataStore s Protocol Buffers. Kód je psán s důrazem na bezpečnost (View Binding) a efektivitu (asynchronní operace pomocí korutin).
