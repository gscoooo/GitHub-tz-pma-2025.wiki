# Architektura a klíčové části kódu aplikace Jídelníček

## 1. Základní Architektura (Single-Activity)

Aplikace je postavena na moderním principu Single-Activity Architecture. To znamená, že máme pouze jednu hlavní aktivitu (MainActivity) a všechny ostatní obrazovky jsou Fragmenty.

MainActivity.kt

Kde: app/src/main/java/com/example/myapp100semestralka/MainActivity.kt

Logika: Hlavním úkolem MainActivity je hostovat NavHostFragment (kontejner pro ostatní fragmenty) a nastavit horní lištu (Toolbar/ActionBar) tak, aby spolupracovala s navigačním systémem.

```Kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private lateinit var navController: NavController

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // 1. Nastavíme náš Toolbar z layoutu jako oficiální ActionBar.
        setSupportActionBar(binding.toolbar)

        // 2. Najdeme NavHostFragment a získáme z něj NavController.
        val navHostFragment = supportFragmentManager
            .findFragmentById(R.id.nav_host_fragment) as NavHostFragment
        navController = navHostFragment.navController

        // 3. Propojíme NavController s ActionBarem.
        // Díky tomu se automaticky mění titulky a zobrazuje šipka zpět.
        setupActionBarWithNavController(navController)
    }

    // Metoda pro správnou funkci šipky zpět v horní liště.
    override fun onSupportNavigateUp(): Boolean {
        return navController.navigateUp() || super.onSupportNavigateUp()
    }
}
```

**Na co se mohou ptát:**

Proč setSupportActionBar(binding.toolbar)? 
- Tímto příkazem říkáme aktivitě, že nemá používat výchozí ActionBar z tématu, ale má místo něj použít Toolbar, který jsme si definovali v našem XML layoutu. To nám dává plnou kontrolu nad jeho vzhledem a pozicí.

Co dělá setupActionBarWithNavController? 
- Automaticky propojuje horní lištu s navigačním grafem. Díky tomu se v liště sám od sebe zobrazuje label (štítek) aktuálního fragmentu a objeví se šipka "zpět", pokud je v navigační historii kam se vrátit.

## 2. Navigace a logika prvního spuštění

Navigaci řídí knihovna Navigation Component. Klíčovým souborem je nav_graph.xml, který definuje všechny obrazovky a přechody.

WelcomeFragment.kt - Logika "Brány"

Kde: app/src/main/java/com/example/myapp100semestralka/ui/WelcomeFragment.kt

Logika: Tento fragment slouží jako "brána" do aplikace. Při svém vytvoření zkontroluje, zda už uživatel zadal své jméno. Pokud ano, okamžitě ho přesměruje na hlavní obrazovku. Pokud ne, zobrazí se formulář.

```Kotlin
class WelcomeFragment : Fragment() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Získáme přístup k SharedPreferences
        val sharedPrefs = requireActivity().getSharedPreferences("user_prefs", Context.MODE_PRIVATE)
        // Zkusíme načíst jméno. Pokud neexistuje, vrátí se null.
        val userName = sharedPrefs.getString("user_name", null)

        // Klíčová podmínka: Pokud jméno NENÍ null (už existuje)...
        if (userName != null) {
            // ...okamžitě přejdeme na hlavní obrazovku.
            // Akce je definována v nav_graph.xml a maže historii, aby se nedalo vrátit zpět.
            findNavController().navigate(R.id.action_welcomeFragment_to_mainFragment)
        }
        // Pokud je jméno null, neděláme nic a necháme fragment normálně zobrazit.
    }
    
    // ... zbytek kódu pro uložení dat po kliknutí na tlačítko ...
}
```


**Na co se mohou ptát:**

Proč je tato logika v onCreate a ne v onViewCreated? 
- Protože onCreate se volá dříve, ještě předtím, než se začne vytvářet a zobrazovat layout fragmentu. Pokud chceme provést okamžité přesměrování, je to nejefektivnější místo – ušetříme systém od zbytečné práce s kreslením layoutu, který by se stejně hned opustil.

Jak funguje
- action_welcomeFragment_to_mainFragment? V nav_graph.xml má tato akce speciální atributy app:popUpTo="@id/nav_graph" a app:popUpToInclusive="true". To zajišťuje, že po přechodu na mainFragment se welcomeFragment z historie (back stacku) odstraní. Uživatel se tak nemůže tlačítkem "zpět" vrátit z hlavní obrazovky na uvítací.

## 3. Architektura hlavní obrazovky (MVVM a reaktivní programování)

Toto je srdce celé aplikace. Používáme zde moderní architekturu MVVM (Model-View-ViewModel) a reaktivní přístup k datům.

MainViewModel.kt - Příprava dat

Kde: app/src/main/java/com/example/myapp100semestralka/ui/MainViewModel.kt

Logika: ViewModel má za úkol komunikovat s databází a připravit data pro zobrazení. Používá Flow z databáze a převádí ho na LiveData, které může Fragment snadno "pozorovat".

```Kotlin
class MainViewModel(application: Application) : AndroidViewModel(application) {

    private val foodItemDao: FoodItemDao
    // ...

    // Toto LiveData drží seznam všech jídel pro dnešní den.
    val todayFoodItems: LiveData<List<FoodItem>>

    init {
        val db = AppDatabase.getDatabase(application)
        foodItemDao = db.foodItemDao()

        // ... načtení SharedPreferences ...

        // 1. Získáme Flow (datovou "trubku") z databáze.
        // 2. Pomocí .asLiveData() ho převedeme na LiveData.
        todayFoodItems = foodItemDao.getFoodItemsForDate(getTodayDate()).asLiveData()

        // 3. Pozorujeme změny v tomto seznamu.
        todayFoodItems.observeForever { foodItemsList ->
            // Kdykoliv se seznam změní, přepočítáme kalorie.
            val totalCalories = foodItemsList.sumOf { food -> food.calories }
            _remainingCalories.value = caloriesTarget - totalCalories
        }
    }
}
```


MainFragment.kt - Zobrazení dat

Kde: app/src/main/java/com/example/myapp100semestralka/ui/MainFragment.kt

Logika: Fragment je "hloupý". Jeho jediným úkolem je "pozorovat" LiveData z ViewModelu a když přijdou nová data, předat je adaptéru, který zařídí zobrazení.

```Kotlin
class MainFragment : Fragment() {

    private val viewModel: MainViewModel by viewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        
        // ... nastavení adapteru ...

        // `observe` je klíčová metoda. Tento kód se automaticky spustí vždy,
        // když se změní data v `todayFoodItems` ve ViewModelu.
        viewModel.todayFoodItems.observe(viewLifecycleOwner) { foodItems ->
            // Když přijdou nová data (seznam jídel), pošleme je do adaptéru.
            adapter.submitList(foodItems)
        }
        
        // Stejným způsobem pozorujeme i zbývající kalorie.
        viewModel.remainingCalories.observe(viewLifecycleOwner) { remaining ->
            // ... aktualizace textu s kaloriemi ...
        }
    }
}
```

**Na co se mohou ptát:**

Jaký je rozdíl mezi Flow a LiveData?
- Flow je moderní a velmi flexibilní nástroj z Kotlin Coroutines pro práci s asynchronními proudy dat. Room ho umí vracet nativně.
- LiveData je starší, ale stále velmi užitečný nástroj z Android Jetpack. Jeho hlavní výhoda je, že je "Lifecycle-aware" – ví o životním cyklu fragmentu a automaticky pozastaví/obnoví posílání dat, aby se předešlo chybám a únikům paměti.
- V naší aplikaci kombinujeme to nejlepší z obou světů: Získáme flexibilní Flow z databáze a převedeme ho na bezpečné LiveData pro komunikaci s UI.

Co je to observeForever vs. observe?
- observe(viewLifecycleOwner, ...) používáme ve Fragmentu. Je to bezpečnější, protože pozorování je automaticky svázáno s životním cyklem fragmentu.
- observeForever(...) používáme ve ViewModelu. ViewModel nemá tak komplexní životní cyklus, takže zde můžeme pozorovat "navždy" (po celou dobu existence ViewModelu), což nám umožňuje reagovat na změny v datech a odvozovat z nich další data (jako remainingCalories).

## 4. Zobrazení seznamu (RecyclerView a Adapter)

Pro efektivní zobrazení potenciálně dlouhého seznamu jídel se používá RecyclerView.

FoodAdapter.kt

Kde: app/src/main/java/com/example/myapp100semestralka/ui/FoodAdapter.kt

Logika: Adapter je most mezi daty a RecyclerView. Dědíme z ListAdapter, což je moderní verze, která umí velmi efektivně počítat rozdíly mezi starým a novým seznamem dat pomocí DiffUtil.

// V konstruktoru přijímáme "lambda funkci", která se má spustit, když se klikne na smazání.

```Kotlin
class FoodAdapter(private val onDeleteClicked: (FoodItem) -> Unit) 
    : ListAdapter<FoodItem, FoodAdapter.FoodViewHolder>(FoodDiffCallback()) {

    // ViewHolder drží reference na jednotlivé pohledy (TextView, ImageView) v jednom řádku.
    class FoodViewHolder(private val binding: ItemFoodBinding) : RecyclerView.ViewHolder(binding.root) {
        // Metoda `bind` naplní pohledy daty z konkrétního objektu.
        fun bind(foodItem: FoodItem, onDeleteClicked: (FoodItem) -> Unit) {
            // ... nastavení textů ...

            // Nastavíme listener na ikonu pro smazání.
            binding.imageViewDelete.setOnClickListener { 
                // Zavoláme lambda funkci, kterou jsme dostali zvenčí.
                onDeleteClicked(foodItem)
            }
        }
    }

    // ... metody onCreateViewHolder a onBindViewHolder ...
}

// DiffUtil pomáhá adaptéru zjistit, co přesně se v seznamu změnilo,
// a překreslit jen to, co je nutné. Je to velmi efektivní.
class FoodDiffCallback : DiffUtil.ItemCallback<FoodItem>() {
    override fun areItemsTheSame(oldItem: FoodItem, newItem: FoodItem): Boolean {
        return oldItem.id == newItem.id
    }
    override fun areContentsTheSame(oldItem: FoodItem, newItem: FoodItem): Boolean {
        return oldItem == newItem
    }
}
```


**Na co se mohou ptát:**

Proč používáme RecyclerView a ne jen ListView nebo ScrollView? 
- RecyclerView je mnohem výkonnější. Nenačítá všechny položky seznamu najednou, ale pouze ty, které jsou vidět na obrazovce (plus pár okolních). Když uživatel scrolluje, staré pohledy, které zmizí z obrazovky, se "recyklují" a znovu použijí pro zobrazení nových dat. To šetří paměť a zabraňuje sekání u dlouhých seznamů.

Co je to "callback" (onDeleteClicked) a proč ho používáme? 
- Adapter by neměl přímo komunikovat s ViewModelem. Je to špatná praxe. Místo toho Adapter jen oznámí "ven": "Hej, uživatel chce smazat tuto položku!". Fragment si toto oznámení "poslechne" a on je ten, kdo následně řekne ViewModelu, aby data smazal. Tento mechanismus (callback) zajišťuje správné oddělení zodpovědností.