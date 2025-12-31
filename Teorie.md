**1. Layouty (Rozvržení)**

Teorie: Layout definuje vizuální strukturu uživatelského rozhraní (UI). V klasickém Androidu se píší v XML. Layouty jsou kontejnery (ViewGroup), které drží ostatní prvky (View - tlačítka, texty).

ConstraintLayout: Nejmodernější a nejpoužívanější. Prvky se umisťují relativně vůči sobě nebo okrajům (pomocí "constraints"). Je plochý (efektivní pro vykreslování).

LinearLayout: Skládá prvky vedle sebe (horizontálně) nebo pod sebe (vertikálně).

FrameLayout: Jednoduchý, prvky se vrství na sebe (Z-index).

Kód (XML - ConstraintLayout):

```XML
<androidx.constraintlayout.widget.ConstraintLayout 
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/helloText"
        android:text="Ahoj světe"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

**2. Activity (Aktivita)**

Teorie: Základní stavební kámen aplikace. Představuje jednu obrazovku, se kterou uživatel interaguje. Má svůj životní cyklus (Lifecycle), o který se stará systém.

Klíčová metoda: onCreate() – zde se inicializuje UI (setContentView).

Životní cyklus: onCreate -> onStart -> onResume (běží) -> onPause -> onStop -> onDestroy.


Shutterstock
Kód (Kotlin):

```Kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main) // Propojení s XML
        
        // Zde inicializuješ logiku
    }
}
```

**3. Fragments (Fragmenty)**

Teorie: Fragment je "pod-část" aktivity. Představuje znovupoužitelnou část UI. Fragment musí být hostován v Aktivitě.

Umožňuje flexibilnější UI (např. na tabletu dva fragmenty vedle sebe, na mobilu každý zvlášť).

Má vlastní životní cyklus, který je vázaný na životní cyklus Aktivity.

Kód (Kotlin):

```Kotlin
class MujFragment : Fragment(R.layout.fragment_muj) {
    
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        // Práce s prvky uvnitř fragmentu
    }
}
```

**4. Intent (Záměr)**

Teorie: Objekt pro komunikaci mezi komponentami (např. spuštění nové Aktivity).

Explicitní Intent: Přesně říkáš, co spustit (např. z MainActivity spusť DetailActivity).

Implicitní Intent: Říkáš "chci udělat akci" (např. otevřít web, vyfotit fotku) a systém najde vhodnou aplikaci.

Kód (Spuštění nové aktivity):

```Kotlin
val intent = Intent(this, DruhaActivity::class.java)
intent.putExtra("KLIC_DAT", "Nějaká hodnota") // Předání dat
startActivity(intent)
```

**5. Toast vs. Snackbar**

Slouží k zobrazení krátkých informací uživateli.

Toast: Jednoduchá "bublina", která se objeví a sama zmizí.

Nelze s ní interagovat.

```Kotlin
Toast.makeText(context, "Uloženo!", Toast.LENGTH_SHORT).show()
```

Snackbar: Modernější, zobrazuje se dole. Může obsahovat akční tlačítko (např. "UNDO" / "ZPĚT"). Je vázaný na konkrétní View.

```Kotlin
Snackbar.make(view, "Položka smazána", Snackbar.LENGTH_LONG)
    .setAction("ZPĚT") { /* kód pro vrácení akce */ }
    .show()
```

**6. SharedPreferences vs. DataStore**

Ukládání malého množství dat (nastavení aplikace, high score, login token).

SharedPreferences (Starší):

Ukládá data jako Key-Value páry.

API je jednoduché, ale operace na hlavním vlákně mohou blokovat UI (i když apply() je asynchronní).

```Kotlin
val sharedPref = getSharedPreferences("MojeNastaveni", Context.MODE_PRIVATE)
// Zápis
sharedPref.edit().putString("username", "Pepa").apply()
// Čtení
val user = sharedPref.getString("username", "Neznámý")
```

DataStore (Novější - Jetpack): Náhrada za SharedPreferences. Běží na Coroutines a Flow (asynchronní, neblokuje UI). Typová bezpečnost (Type-safe) s Proto DataStore nebo Key-Value s Preferences DataStore.

```Kotlin
// Příklad použití (zjednodušeně)
context.dataStore.edit { settings ->
    settings[EXAMPLE_KEY] = true
}
```

**7. Tvorba navigace (Navigation Component)**

Teorie: Součást Android Jetpack. Řeší přechody mezi fragmenty v rámci jedné Aktivity ("Single Activity Architecture").

NavGraph (XML): Mapa všech obrazovek a šipek mezi nimi.

NavController: Objekt, který řídí samotnou navigaci.

NavHostFragment: Místo v layoutu, kde se střídají fragmenty.

Kód (Kotlin):

```Kotlin
// Přechod na jinou obrazovku
findNavController().navigate(R.id.action_home_to_detail)
```

**8. Room (Databáze)**

Teorie: Abstrakční vrstva nad SQLite. Umožňuje ukládat strukturovaná data do lokální databáze v telefonu. Skládá se ze tří částí:

Entity: Tabulka v databázi (Kotlin data class).

DAO (Data Access Object): Interface s metodami pro přístup (Insert, Delete, Query).

Database: Hlavní bod, který drží databázi.

Kód:

```Kotlin
// 1. Entity
@Entity
data class User(@PrimaryKey val uid: Int, val name: String)

// 2. DAO
@Dao
interface UserDao {
    @Query("SELECT * FROM User")
    suspend fun getAll(): List<User> // suspend = pro korutiny

    @Insert
    suspend fun insert(user: User)
}
```

**9. Kotlin Coroutines (Korutiny)**

Teorie: Způsob, jak psát asynchronní kód (běžící na pozadí) sekvenčním stylem. Důležité, aby se "nezasekl" telefon (ANR error) při stahování dat nebo práci s DB.

suspend funkce: Funkce, která může být pozastavena a znovu spuštěna (čeká např. na data z DB).

Scope: Definuje životnost (např. viewModelScope žije, dokud žije ViewModel).

Dispatchers: Určují vlákno (IO pro databáze/síť, Main pro UI).

Kód:

```Kotlin
// Ve ViewModelu
viewModelScope.launch(Dispatchers.IO) {
    // Tady běží kód na pozadí (např. dotaz do Room DB)
    val data = database.userDao().getAll()
    
    withContext(Dispatchers.Main) {
        // Tady aktualizujeme UI s načtenými daty
    }
}
```

**10. Firebase a Firestore**

Teorie:

Firebase: Platforma od Google poskytující backend-as-a-service (Auth, Analytics, Crashlytics...).

Firestore: Cloudová NoSQL databáze.

Data se ukládají jako Dokumenty, které jsou sdruženy v Kolekcích.

Hlavní výhoda: Real-time updates (když se změní data na serveru, aplikace se hned aktualizuje).

Kód (Přidání dat):

```Kotlin
val db = Firebase.firestore
val user = hashMapOf("first" to "Ada", "last" to "Lovelace")

db.collection("users")
    .add(user)
    .addOnSuccessListener { documentReference ->
        Log.d(TAG, "DocumentSnapshot added with ID: ${documentReference.id}")
    }
    .addOnFailureListener { e ->
        Log.w(TAG, "Error adding document", e)
    }
```