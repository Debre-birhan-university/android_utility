# Mobile Application Development   Lab Manual

- Chapter 6: Data and File Storage 
- Chapter 7: Location and Map

by Estifanos Abebaw | Platform: Android (Kotlin)

## 0. How to Use This Manual

| Part | Project | Labs | Topics |
| --- | --- | --- | --- |
| I | StorageLabs | 1–8 | Data lifecycles, file storage, shared storage, SharedPreferences, DataStore, SQLite, Cursor, Room |
| II | LocationLabs | 9–16 | Permissions, location fixes, updates, positioning technologies, coordinates, geocoding, maps, geofencing, foreground service, privacy |

Every lab follows the same pattern:

- Objectives: what you will be able to do.

- Steps: small, numbered, in order. Type the code yourself where you can; it sticks better than pasting.

- Checkpoint: what you should see. If you do not see it, stop and fix it before moving on.

- Questions: short written answers for your lab report.

Labs marked (Optional) extend the lecture. All others are core.

### 0.1 What you need

- Android Studio (current stable release).

- An emulator with a Google Play system image, API 34 or higher (Device Manager → Create Device → choose an image that shows the Play Store icon). The location and maps labs need Google Play services.

- One physical Android phone is strongly recommended for Labs 12, 16 and 17 (real satellites, real sensors, real battery behaviour).

- A Google account (Lab 15 only) and an internet connection.

### 0.2 Conventions

- All code is Kotlin. Imports are left out: press Alt+Enter  on a red class name to import it. When Studio offers a choice, pick android.location.Location, android.database.Cursor, android.location.Geocoder and com.google.android.gms.location.Priority.

- A layout spec table lists the views to drag into the layout. Use a vertical LinearLayout with 16dp padding as the root, and put long outputs inside a ScrollView. Use the ids exactly as written or the code will not compile.

- Layout files are named activity_labNN.xml, so ViewBinding generates ActivityLabNNBinding (for example activity_lab02.xml → ActivityLab02Binding).

- If the first view hides under the status bar (Android 15 and later draw edge-to-edge), add android:fitsSystemWindows="true" to the root layout.

### 0.3 Tools you will use
| Tool | Where to find it | Used for |
| --- | --- | --- |
| Device Explorer | View → Tool Windows → Device Explorer | Browse the device's files, shared_prefs and databases folders |
| Database Inspector | View → Tool Windows → App Inspection | Live view of SQLite and Room tables |
| Logcat | View → Tool Windows → Logcat | Debug output (Log.d) and error messages |
| Extended Controls | “⋮” on the emulator toolbar → Location | Set a fake position or play a GPX route |

## Part I   Chapter 6: Data and File Storage

### Project A setup (do once)

Step A1. File → New → New Project → Empty Views Activity. Name: StorageLabs. Package: com.example.storagelabs. Language: Kotlin. Minimum SDK: API 30. (From API 29 onward scoped storage applies, so you will not need the old WRITE_EXTERNAL_STORAGE permission.) and click finish

Step A2. Enable ViewBinding. In app/build.gradle.kts, inside the android { } block add the following, then click Sync Now.

```kotlin
buildFeatures {
    viewBinding = true
}
```

Step A3. Replace MainActivity with a simple lab menu. Every time you finish creating a lab activity, add one line to the labs list.

```kotlin
class MainActivity : AppCompatActivity() {
    private val labs = listOf<Pair<String, Class<*>>>(
        // "Lab 1 – Data lifecycles" to Lab01Activity::class.java,   <- add one line per lab
    )

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val list = ListView(this).apply { fitsSystemWindows = true }
        list.adapter = ArrayAdapter(this, android.R.layout.simple_list_item_1, labs.map { it.first })
        list.setOnItemClickListener { _, _, pos, _ -> startActivity(Intent(this, labs[pos].second)) }
        setContentView(list)
    }
}
```

Step A4. To create a lab: right-click the package → New → Activity → Empty Views Activity. Name it Lab01Activity (layout name activity_lab01). Studio registers it in the manifest. In every new activity, delete the template's enableEdgeToEdge() and ViewCompat.setOnApplyWindowInsetsListener(...) lines and use the code given in the lab instead.

### Lab 4   SharedPreferences

Time: 50 min · Covers: key-value storage, supported types, custom vs activity-based preferences, apply() vs commit(), XML file location, storing a login flag.

Objectives

- Save and load String, Int, Boolean, Float and Long values.

- Inspect the XML file SharedPreferences creates.

- Keep a user logged in with a flag, and explain why you never store a password this way.

Step 1. Create Lab04Activity with this layout spec.
| Id | View | Notes |
| --- | --- | --- |
| etName | EditText | hint “name” |
| etFontSize | EditText | inputType number, hint “font size” |
| swDark | SwitchCompat | text “Dark mode” |
| rbRating | RatingBar | numStars 5, stepSize 0.5 |
| btnSave, btnLoad, btnClear | Button | Save, Load, Clear |
| btnLogin | Button | Log in / Log out (toggle) |
| tvStatus | TextView | session status |
| tvOutput | TextView | messages |

Step 2. Add the code.

```kotlin
class Lab04Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab04Binding
    // Custom preferences -> /data/data/<package>/shared_prefs/settings.xml
    private val prefs by lazy { getSharedPreferences("settings", MODE_PRIVATE) }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab04Binding.inflate(layoutInflater)
        setContentView(b.root)
        b.btnSave.setOnClickListener { save() }
        b.btnLoad.setOnClickListener { load() }
        b.btnClear.setOnClickListener { prefs.edit().clear().apply(); b.tvOutput.text = "Cleared" }
        b.btnLogin.setOnClickListener {
            val now = prefs.getBoolean("isLoggedIn", false)
            prefs.edit().putBoolean("isLoggedIn", !now).apply()
            refreshSession()
        }
        load()
        refreshSession()
    }

    private fun save() {
        prefs.edit()
            .putString("name", b.etName.text.toString())
            .putInt("fontSize", b.etFontSize.text.toString().toIntOrNull() ?: 16)
            .putBoolean("darkMode", b.swDark.isChecked)
            .putFloat("rating", b.rbRating.rating)
            .putLong("lastSaved", System.currentTimeMillis())
            .apply()                                   // asynchronous write
        AppCompatDelegate.setDefaultNightMode(
            if (b.swDark.isChecked) AppCompatDelegate.MODE_NIGHT_YES else AppCompatDelegate.MODE_NIGHT_NO
        )
        b.tvOutput.text = "Saved"
    }

    private fun load() {
        b.etName.setText(prefs.getString("name", ""))
        b.etFontSize.setText(prefs.getInt("fontSize", 16).toString())
        b.swDark.isChecked = prefs.getBoolean("darkMode", false)
        b.rbRating.rating = prefs.getFloat("rating", 0f)
        val t = prefs.getLong("lastSaved", 0L)
        b.tvOutput.text = if (t == 0L) "Nothing saved yet" else "Last saved: ${Date(t)}"
    }

    private fun refreshSession() {
        b.tvStatus.text =
            if (prefs.getBoolean("isLoggedIn", false)) "Welcome back! (isLoggedIn = true)" else "Logged out"
    }
}
```

Step 3. Run, fill all fields, press Save, then force-stop the app (Stop button) and relaunch. All values should reload. Toggle Log in, stop and relaunch: the session status must persist.

Step 4. Inspect the XML. In Device Explorer open /data/data/com.example.storagelabs/shared_prefs/settings.xml. Identify each key, its XML tag (string, int, boolean, float, long) and its value.

Step 5. Activity-based preferences. Add this line inside save():

```kotlin
getPreferences(MODE_PRIVATE).edit().putString("lastScreen", "Lab04").apply()   // activity-based
```

Save again and look in shared_prefs/. A second file named after the activity class (Lab04Activity.xml) now exists. This is the difference between getPreferences() and getSharedPreferences(name).

Step 6. apply() vs commit(). Add a temporary line and display the result:

```kotlin
val ok = prefs.edit().putString("probe", "x").commit()   // synchronous, returns Boolean
b.tvOutput.text = "commit() returned $ok"
```

Step 7. Challenge. Listen for changes. Keep the listener in a property, because SharedPreferences holds only a weak reference to it:

```kotlin
private val listener = SharedPreferences.OnSharedPreferenceChangeListener { _, key ->
    Log.d("Lab04", "Preference changed: $key")
}
// onStart: prefs.registerOnSharedPreferenceChangeListener(listener)
// onStop:  prefs.unregisterOnSharedPreferenceChangeListener(listener)
```

Checkpoint: values survive a process kill; settings.xml shows five entries plus isLoggedIn; Lab04Activity.xml appears after Step 5.

Questions

- Why is a login flag acceptable in SharedPreferences, but a plain-text password is not? What should be stored instead?

- When is commit() preferable to apply(), and what is the cost on the main thread?

- The slides call SharedPreferences “synchronous and error-prone”. Give one situation where it can block or fail.

- Why should large data (for example 5,000 chat messages) not go into SharedPreferences?

### Lab 1   Data Lifecycles and Choosing the Right Storage

Time: 40 min · Covers: persistence; UI, session and persistent state; data storage vs file storage; the storage types available on Android.

Objectives

- Show experimentally the difference between UI state, session state and persistent state.

- Choose a suitable storage type for a given piece of data using size, structure, access pattern and sharing.

Step 1. Create Lab01Activity with this layout spec.
| Id | View | Text |
| --- | --- | --- |
| tvUi | TextView | UI state |
| tvSession | TextView | Session state |
| tvPersistent | TextView | Persistent state |
| btnPlus | Button | +1 |

Step 2. Three counters, three lifetimes. Type this code:

```kotlin
// A singleton lives as long as the app's process = SESSION state
object SessionHolder { var count = 0 }

class Lab01Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab01Binding
    private var uiCount = 0                                   // lives inside this Activity = UI state
    private val prefs by lazy { getSharedPreferences("lab01", MODE_PRIVATE) }  // on disk = PERSISTENT state

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab01Binding.inflate(layoutInflater)
        setContentView(b.root)
        b.btnPlus.setOnClickListener {
            uiCount++
            SessionHolder.count++
            prefs.edit().putInt("count", prefs.getInt("count", 0) + 1).apply()
            render()
        }
        render()
    }

    private fun render() {
        b.tvUi.text = "UI state: $uiCount"
        b.tvSession.text = "Session state: ${SessionHolder.count}"
        b.tvPersistent.text = "Persistent state: ${prefs.getInt("count", 0)}"
    }
}
```

Step 3. Register the lab in the menu, run the app, and perform each action in the table. Write down what you observe, then compare with the expected column.
| Action | UI | Session | Persistent |
| --- | --- | --- | --- |
| Tap +1 five times | 5 | 5 | 5 |
| Rotate the emulator (rotate buttons on the toolbar) | 0 | 5 | 5 |
| Stop the app with the red Stop button in Android Studio, then relaunch | 0 | 0 | 5 |
| Settings → Apps → StorageLabs → Storage → Clear storage, relaunch | 0 | 0 | 0 |

Step 4. Classification exercise. For each item decide (a) which lifecycle it belongs to and (b) the best storage: preferences/DataStore, database, internal file, shared media, Storage Access Framework (SAF), or cloud. Justify using size, structure, access frequency and sharing.
| # | Data |
| --- | --- |
| 1 | The user's display name |
| 2 | Thousands of chat messages with sender and time |
| 3 | Photos and videos taken in your app that should appear in the Gallery |
| 4 | Whether onboarding has been completed |
| 5 | Text typed into an EditText that has not been submitted |
| 6 | The current login session |
| 7 | A debug log file |
| 8 | A PDF the user downloaded and wants to open in other apps |
| 9 | A backup of the user's data that must work on a new phone |
| 10 | Dark-mode choice |

Checkpoint: your table from Step 3 matches the expected values. Discuss your answers with your instructor or lab group.

Questions

- Why does the UI counter reset on rotation but the session counter does not?

- Which of the three states would you lose if Android killed your process in the background?

- State two differences between data storage and file storage (form, access method).

### Lab 2   File Storage: Internal and App-Specific External

Time: 60 min · Covers: File API, filesDir, openFileOutput, cacheDir, getExternalFilesDir(), privacy of internal storage, deletion on uninstall.

Objectives

- Write, read, list and delete files in internal storage.

- Write to app-specific external storage and compare it with internal storage.

- Locate your files on the device and prove they disappear on uninstall.

Step 1. Create Lab02Activity with this layout spec.
| Id | View | Hint / Text |
| --- | --- | --- |
| etFilename | EditText | file name (for example note.txt) |
| etContent | EditText | content (multi-line) |
| btnSaveInt | Button | Save (internal) |
| btnReadInt | Button | Read (internal) |
| btnList | Button | List files |
| btnDelete | Button | Delete (internal) |
| btnSaveExt | Button | Save (external app-specific) |
| btnReadExt | Button | Read (external app-specific) |
| tvOutput | TextView | inside a ScrollView |

Step 2. Add the activity code.

```kotlin
class Lab02Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab02Binding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab02Binding.inflate(layoutInflater)
        setContentView(b.root)

        b.btnSaveInt.setOnClickListener { safe { saveInternal(name(), b.etContent.text.toString()) } }
        b.btnReadInt.setOnClickListener { safe { readInternal(name()) } }
        b.btnList.setOnClickListener { safe { listFiles() } }
        b.btnDelete.setOnClickListener { safe { deleteInternal(name()) } }
        b.btnSaveExt.setOnClickListener { safe { saveExternal(name(), b.etContent.text.toString()) } }
        b.btnReadExt.setOnClickListener { safe { readExternal(name()) } }
    }

    private fun name() = b.etFilename.text.toString().trim().ifEmpty { "myfile.txt" }
    private fun say(msg: String) { b.tvOutput.text = msg }
    private fun safe(block: () -> Unit) = try { block() } catch (e: Exception) { say("Error: ${e.javaClass.simpleName}: ${e.message}") }

    // ---------- Internal storage: private, no permission ----------
    private fun saveInternal(name: String, text: String) {
        openFileOutput(name, Context.MODE_PRIVATE).use { it.write(text.toByteArray()) }   // stream API
        say("Saved to ${File(filesDir, name).absolutePath}")
    }

    private fun readInternal(name: String) {
        val file = File(filesDir, name)                                                   // File API
        say(if (file.exists()) file.readText() else "No such file: $name")
    }

    private fun deleteInternal(name: String) =
        say(if (File(filesDir, name).delete()) "Deleted $name" else "Nothing deleted")

    private fun listFiles() {
        val internal = filesDir.list()?.joinToString("\n") ?: "(none)"
        val externalDir = getExternalFilesDir(null)
        val external = externalDir?.list()?.joinToString("\n") ?: "(none)"
        say("INTERNAL ${filesDir.absolutePath}\n$internal\1\nEXTERNAL ${externalDir?.absolutePath}\n$external")
    }

    // ---------- External, app-specific: private to the app, deleted on uninstall ----------
    private fun saveExternal(name: String, text: String) {
        if (Environment.getExternalStorageState() != Environment.MEDIA_MOUNTED) return say("External storage not available")
        val dir = getExternalFilesDir(null) ?: return say("No external directory")
        File(dir, name).writeText(text)
        say("Saved to ${File(dir, name).absolutePath}")
    }

    private fun readExternal(name: String) {
        val file = File(getExternalFilesDir(null), name)
        say(if (file.exists()) file.readText() else "No such file: $name")
    }
}
```

Step 3. Run the lab. Save hello.txt internally with the content Hello world!, read it back, then save outside.txt externally and press List files.

Step 4. Find the files. Open Device Explorer and navigate to:

- /data/data/com.example.storagelabs/files/ (internal)

- /sdcard/Android/data/com.example.storagelabs/files/ (external app-specific)

Step 5. Cache. Add a button or temporary code that writes File(cacheDir, "tmp.txt").writeText("temp"). Then go to Settings → Apps → StorageLabs → Storage → Clear cache. Check which files survived.

Step 6. Permissions. Open AndroidManifest.xml and confirm there is no storage permission. Everything above worked without one.

Step 7. Uninstall test. Uninstall the app (long-press the icon → App info → Uninstall), reinstall it from Studio and press List files.

Checkpoint: after Step 3 the output shows both absolute paths; after Step 5 tmp.txt is gone but hello.txt remains; after Step 7 both folders are empty.

Questions

- Complete the table from your observations.
|  | Internal | External app-specific |
| --- | --- | --- |
| Directory API |  |  |
| Permission needed |  |  |
| Readable by other apps? |  |  |
| Removed on uninstall? |  |  |

- What exception do you get if you call openFileInput("missing.txt")? How would you handle it?

- Which of your two storages would you pick for a 200 MB offline map file, and why?

### Lab 3   Shared Storage: MediaStore, Photo Picker, SAF and All-Files Access

Time: 60 min · Covers: shared media, shared documents, Storage Access Framework, MANAGE_EXTERNAL_STORAGE, Environment.isExternalStorageManager(), the storage-type permission table.

Objectives

- Save an image to shared storage with MediaStore and see it in the Gallery.

- Pick media with the system Photo Picker and read/write documents with SAF, with no permissions.

- Understand when all-files access is requested and why Google Play restricts it.

Step 1. Create Lab03Activity with this layout spec.
| Id | View | Text |
| --- | --- | --- |
| btnSaveImage | Button | Save image to Pictures (MediaStore) |
| btnPick | Button | Pick image (Photo Picker) |
| imgPreview | ImageView | height 200dp |
| btnCreateDoc | Button | Create document (SAF) |
| btnOpenDoc | Button | Open document (SAF) |
| btnAllFiles | Button | Check all-files access |
| tvOutput | TextView |  |

Step 2. Add the code.

```kotlin
class Lab03Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab03Binding

    // Photo Picker: no permission needed
    private val pickMedia = registerForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
        if (uri != null) { b.imgPreview.setImageURI(uri); say("Picked: $uri") } else say("Nothing selected")
    }
    // SAF: the user chooses the location through the system file picker
    private val createDoc = registerForActivityResult(ActivityResultContracts.CreateDocument("text/plain")) { uri ->
        if (uri != null) {
            contentResolver.openOutputStream(uri)?.use { it.write("Written through the Storage Access Framework".toByteArray()) }
            say("Created: $uri")
        }
    }
    private val openDoc = registerForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
        if (uri != null) {
            val text = contentResolver.openInputStream(uri)?.bufferedReader()?.use { it.readText() }
            say("Read from $uri\1\n$text")
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab03Binding.inflate(layoutInflater)
        setContentView(b.root)
        b.btnSaveImage.setOnClickListener { saveImageToPictures() }
        b.btnPick.setOnClickListener {
            pickMedia.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
        }
        b.btnCreateDoc.setOnClickListener { createDoc.launch("lab3_note.txt") }
        b.btnOpenDoc.setOnClickListener { openDoc.launch(arrayOf("text/*")) }
        b.btnAllFiles.setOnClickListener { checkAllFilesAccess() }
    }

    private fun say(msg: String) { b.tvOutput.text = msg }

    private fun saveImageToPictures() {
        val bmp = Bitmap.createBitmap(400, 400, Bitmap.Config.ARGB_8888)
            .apply { eraseColor(Color.rgb((0..255).random(), (0..255).random(), (0..255).random())) }
        val values = ContentValues().apply {
            put(MediaStore.Images.Media.DISPLAY_NAME, "lab3_${System.currentTimeMillis()}.png")
            put(MediaStore.Images.Media.MIME_TYPE, "image/png")
            put(MediaStore.Images.Media.RELATIVE_PATH, Environment.DIRECTORY_PICTURES + "/StorageLabs")
        }
        val uri = contentResolver.insert(MediaStore.Images.Media.EXTERNAL_CONTENT_URI, values)
        if (uri == null) return say("Insert failed")
        contentResolver.openOutputStream(uri)?.use { bmp.compress(Bitmap.CompressFormat.PNG, 100, it) }
        say("Saved: $uri")
    }

    private fun checkAllFilesAccess() {
        if (Environment.isExternalStorageManager()) {
            say("MANAGE_EXTERNAL_STORAGE is granted")
        } else {
            say("Not granted. Opening the system settings page...")
            startActivity(Intent(Settings.ACTION_MANAGE_ALL_FILES_ACCESS_PERMISSION))
        }
    }
}
```

Step 3. For the all-files demo add this line to AndroidManifest.xml (above <application>). It is a demonstration only; do not ship it in a normal app.

```kotlin
<uses-permission android:name="android.permission.MANAGE_EXTERNAL_STORAGE"
    tools:ignore="ScopedStorage" />
```

Step 4. Run and test in this order:

- Save image three times, then open the emulator's Photos or Files app and look in Pictures/StorageLabs.

- Pick image: the system picker opens; select one of your images and confirm it shows in the preview.

- Create document, choose Documents, save. Then Open document and select it.

- Check all-files access: the system page opens; switch the toggle for your app on, return and tap again to see “granted”.

- Uninstall the app and check whether Pictures/StorageLabs still contains the images.

Checkpoint: you completed steps 1–4 without ever showing a runtime permission dialog; the images from step 5 remain after uninstall.

Questions

- Using the lecture's permission table: which storage permission, if any, was needed for each action in Step 4?

- Why do saved images survive uninstall here but hello.txt from Lab 2 did not?

- A notes app wants to export a PDF the user chooses where to keep. MediaStore, SAF, or all-files access? Explain.

- Why does Google Play treat MANAGE_EXTERNAL_STORAGE as a sensitive permission?

### Lab 5   Preferences DataStore (the modern alternative)

Time: 55 min · Covers: DataStore, Preferences vs Proto DataStore, coroutines and Flow, migration from SharedPreferences.

Objectives

- Read and write values asynchronously with Preferences DataStore.

- Observe data as a Flow so the UI updates automatically.

- Migrate Lab 4's SharedPreferences file into DataStore.

Step 1. Add the dependency to app/build.gradle.kts (use the latest stable version) and sync.

```kotlin
implementation("androidx.datastore:datastore-preferences:1.1.1")
```

Step 2. Create a file DataStoreExt.kt that defines the store once per process, plus the keys.

```kotlin
val Context.dataStore: DataStore<Preferences> by preferencesDataStore(name = "settings_ds")

object Keys {
    val NAME = stringPreferencesKey("name")
    val DARK = booleanPreferencesKey("darkMode")
    val FONT = intPreferencesKey("fontSize")
    val LAUNCHES = intPreferencesKey("launches")
}
```

Step 3. Create Lab05Activity with this layout spec: etName (EditText), swDark (SwitchCompat), btnSave (Button), btnInc (Button, “Increment counter”), tvState (TextView).

```kotlin
class Lab05Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab05Binding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab05Binding.inflate(layoutInflater)
        setContentView(b.root)

        // WRITE: suspend function, runs off the main thread, atomic
        b.btnSave.setOnClickListener {
            lifecycleScope.launch {
                dataStore.edit { p ->
                    p[Keys.NAME] = b.etName.text.toString()
                    p[Keys.DARK] = b.swDark.isChecked
                }
            }
        }
        b.btnInc.setOnClickListener {
            lifecycleScope.launch {
                dataStore.edit { p -> p[Keys.LAUNCHES] = (p[Keys.LAUNCHES] ?: 0) + 1 }
            }
        }

        // READ: a Flow. The block runs again every time the data changes
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                dataStore.data
                    .catch { e -> if (e is IOException) emit(emptyPreferences()) else throw e }
                    .collect { p ->
                        b.tvState.text = "name = ${p[Keys.NAME] ?: "(not set)"}\n" +
                            "dark = ${p[Keys.DARK] ?: false}\n" +
                            "fontSize = ${p[Keys.FONT] ?: 16}\n" +
                            "launches = ${p[Keys.LAUNCHES] ?: 0}"
                    }
            }
        }
    }
}
```

Step 4. Run. Press Increment counter several times. Notice you never call a refresh method: the collect block updates the text itself. Save a name, kill the app, and relaunch.

Step 5. Inspect. Device Explorer: /data/data/com.example.storagelabs/files/datastore/settings_ds.preferences_pb. It is a binary file, not XML. Why is that safer than hand-editable XML?

Step 6. Migrate from SharedPreferences. Change the DataStore definition in DataStoreExt.kt so it imports the settings file from Lab 4:

```kotlin
val Context.dataStore: DataStore<Preferences> by preferencesDataStore(
    name = "settings_ds",
    produceMigrations = { ctx -> listOf(SharedPreferencesMigration(ctx, "settings")) }
)
```

First use Lab 4 to save a name and font size, then clear Lab 5's data (Clear storage would remove both, so instead uninstall nothing: just run Lab 5 after saving in Lab 4 and before the first DataStore write). When the first read happens, name and fontSize appear in tvState and the old settings.xml is cleaned up.

Step 7. Proto DataStore (read only). Proto DataStore stores a typed object defined in a .proto schema instead of loose keys. It needs the protobuf Gradle plugin, so this lab only discusses it: list one advantage (type safety, no wrong-key bugs) and one cost (extra build setup).

Checkpoint: the counter and name survive a process kill; migrated values appear after Step 6.

Questions

- Compare SharedPreferences and DataStore in a table: threading, return type, error handling, consistency of data.

- What does repeatOnLifecycle(STARTED) protect you from?

- Which of the lecture's data (user name, chat messages, photos) would you put in DataStore, and which not?

### Lab 6   SQLite: DBHelper, Database Adapter and CRUD

Time: 90 min · Covers: SQLite, SQLiteOpenHelper, version management, the database-adapter pattern, writableDatabase, ContentValues, readableDatabase, Cursor, internal and permission-free storage.

Objectives

- Build a DBHelper (creation and versioning) and a database adapter (CRUD) as in the lecture.

- Insert, update, delete, list and search rows, and read results through a Cursor.

- Upgrade a database schema without losing data.

Step 1. DBHelper. Create DBHelper.kt. It only creates the database and manages versions.

```kotlin
class DBHelper(context: Context) : SQLiteOpenHelper(context, DB_NAME, null, DB_VERSION) {

    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL(
            """
            CREATE TABLE $TABLE (
                $COL_ID   INTEGER PRIMARY KEY AUTOINCREMENT,
                $COL_NAME TEXT NOT NULL,
                $COL_DEPT TEXT,
                $COL_AGE  INTEGER,
                $COL_GPA  REAL
            )
            """.trimIndent()
        )
    }

    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        // Step 7 adds the upgrade logic
    }

    companion object {
        const val DB_NAME = "school.db"
        const val DB_VERSION = 1
        const val TABLE = "students"
        const val COL_ID = "_id"
        const val COL_NAME = "name"
        const val COL_DEPT = "dept"
        const val COL_AGE = "age"
        const val COL_GPA = "gpa"
    }
}
```

Step 2. Database adapter. Create StudentDbAdapter.kt. It owns all CRUD, so activities never write SQL. (In the slides getWriteableDatabase() is written this way; in the real API and in Kotlin it is getWritableDatabase() / the property writableDatabase.)

```kotlin
data class Student(val id: Long, val name: String, val dept: String, val age: Int, val gpa: Double)

class StudentDbAdapter(context: Context) {
    private val helper = DBHelper(context)
    private val byId = "${DBHelper.COL_ID} = ?"

    private fun values(name: String, dept: String, age: Int, gpa: Double) = ContentValues().apply {
        put(DBHelper.COL_NAME, name)      // ContentValues = column -> value pairs
        put(DBHelper.COL_DEPT, dept)
        put(DBHelper.COL_AGE, age)
        put(DBHelper.COL_GPA, gpa)
    }

    // ---- write methods use getWritableDatabase() ----
    fun insert(name: String, dept: String, age: Int, gpa: Double): Long =
        helper.writableDatabase.insert(DBHelper.TABLE, null, values(name, dept, age, gpa))   // -1 on failure

    fun update(id: Long, name: String, dept: String, age: Int, gpa: Double): Int =
        helper.writableDatabase.update(DBHelper.TABLE, values(name, dept, age, gpa), byId, arrayOf(id.toString()))

    fun delete(id: Long): Int =
        helper.writableDatabase.delete(DBHelper.TABLE, byId, arrayOf(id.toString()))

    // ---- read methods use getReadableDatabase() and return a Cursor ----
    fun getAll(): Cursor =
        helper.readableDatabase.query(DBHelper.TABLE, null, null, null, null, null, "${DBHelper.COL_NAME} ASC")

    fun search(text: String): Cursor =
        helper.readableDatabase.query(
            DBHelper.TABLE, null, "${DBHelper.COL_NAME} LIKE ?", arrayOf("%$text%"), null, null, "${DBHelper.COL_NAME} ASC"
        )

    fun count(): Long = DatabaseUtils.queryNumEntries(helper.readableDatabase, DBHelper.TABLE)
    fun close() = helper.close()
}
```

Step 3. Create Lab06Activity with this layout spec (the ListView uses height 0dp and weight 1).
| Id | View | Notes |
| --- | --- | --- |
| etName, etDept | EditText | hints “name”, “department” |
| etAge | EditText | inputType number |
| etGpa | EditText | inputType numberDecimal |
| btnAdd, btnUpdate, btnDelete | Button | Add, Update, Delete |
| etSearch, btnSearch | EditText, Button | search by name |
| tvCount | TextView | row count |
| lvStudents | ListView | the list |

Step 4. Activity code. Notice the loop that turns a Cursor into objects and that the cursor is always closed (use).

```kotlin
class Lab06Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab06Binding
    private lateinit var db: StudentDbAdapter
    private var students = listOf<Student>()
    private var selectedId: Long? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab06Binding.inflate(layoutInflater)
        setContentView(b.root)
        db = StudentDbAdapter(this)

        b.btnAdd.setOnClickListener { add() }
        b.btnUpdate.setOnClickListener { update() }
        b.btnDelete.setOnClickListener { delete() }
        b.btnSearch.setOnClickListener { refresh(db.search(b.etSearch.text.toString().trim())) }
        b.lvStudents.setOnItemClickListener { _, _, pos, _ ->
            val s = students[pos]
            selectedId = s.id
            b.etName.setText(s.name); b.etDept.setText(s.dept)
            b.etAge.setText(s.age.toString()); b.etGpa.setText(s.gpa.toString())
        }
        refresh()
    }

    override fun onDestroy() { db.close(); super.onDestroy() }

    private fun age() = b.etAge.text.toString().toIntOrNull() ?: 0
    private fun gpa() = b.etGpa.text.toString().toDoubleOrNull() ?: 0.0
    private fun toast(m: String) = Toast.makeText(this, m, Toast.LENGTH_SHORT).show()

    private fun add() {
        val name = b.etName.text.toString().trim()
        if (name.isEmpty()) return toast("Name is required")
        val id = db.insert(name, b.etDept.text.toString(), age(), gpa())
        toast(if (id == -1L) "Insert failed" else "Inserted row $id")
        clearForm(); refresh()
    }

    private fun update() {
        val id = selectedId ?: return toast("Tap a row first")
        val rows = db.update(id, b.etName.text.toString(), b.etDept.text.toString(), age(), gpa())
        toast("$rows row(s) updated"); clearForm(); refresh()
    }

    private fun delete() {
        val id = selectedId ?: return toast("Tap a row first")
        toast("${db.delete(id)} row(s) deleted"); clearForm(); refresh()
    }

    private fun clearForm() {
        selectedId = null
        listOf(b.etName, b.etDept, b.etAge, b.etGpa).forEach { it.text.clear() }
    }

    private fun refresh(cursor: Cursor = db.getAll()) {
        val list = mutableListOf<Student>()
        cursor.use { c ->
            while (c.moveToNext()) {
                list += Student(
                    c.getLong(c.getColumnIndexOrThrow(DBHelper.COL_ID)),
                    c.getString(c.getColumnIndexOrThrow(DBHelper.COL_NAME)),
                    c.getString(c.getColumnIndexOrThrow(DBHelper.COL_DEPT)) ?: "",
                    c.getInt(c.getColumnIndexOrThrow(DBHelper.COL_AGE)),
                    c.getDouble(c.getColumnIndexOrThrow(DBHelper.COL_GPA))
                )
            }
        }
        students = list
        b.lvStudents.adapter = ArrayAdapter(this, android.R.layout.simple_list_item_1,
            list.map { "${it.id}. ${it.name} | ${it.dept} | age ${it.age} | GPA ${it.gpa}" })
        b.tvCount.text = "Rows: ${list.size}"
    }
}
```

Step 5. Test plan. Perform each row and tick it off.
| # | Action | Expected |
| --- | --- | --- |
| 1 | Add five students with different departments and GPAs | List shows five rows, sorted by name |
| 2 | Tap a row, change the GPA, press Update | “1 row(s) updated”, list refreshes |
| 3 | Tap a row, press Delete | Row disappears, count drops |
| 4 | Search for a letter that appears in some names | Only matching rows listed |
| 5 | Add a row with an empty name | “Name is required”, nothing inserted |
| 6 | Stop the app and relaunch | All data is still there |

Step 6. Inspect the database. Two ways: (a) App Inspection → Database Inspector: select your running process, open school.db, browse students, and run SELECT * FROM students WHERE gpa > 3 live. (b) Device Explorer: /data/data/com.example.storagelabs/databases/school.db.

Step 7. Schema upgrade. Real apps change. Add an email column without deleting users' data. First update onCreate (so new installs have the column), then bump the version and add the upgrade branch:

```kotlin
// in onCreate's CREATE TABLE add:   email TEXT
const val DB_VERSION = 2

override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
    if (oldVersion < 2) db.execSQL("ALTER TABLE $TABLE ADD COLUMN email TEXT")
}
```

Run it over the existing install (do not uninstall). Confirm in Database Inspector that the old rows are intact and the new column exists.

Checkpoint: all six test-plan rows pass and the upgrade keeps your data.

Questions

- Why do we pass arrayOf(...) as selection arguments instead of building the SQL string by hand? What attack does this prevent?

- What does insert() return when it fails? What does update() return?

- In the adapter pattern, what is the job of DBHelper and what is the job of the adapter?

- Why does the database need no permission and why can other apps not read it?

- What would happen if you changed DB_VERSION but left onUpgrade empty?

### Lab 7   Cursor Deep Dive

Time: 45 min · Covers: every Cursor method group in the slides: navigation, position information, data retrieval, column information.

Objectives

- Predict and verify how each navigation method moves the cursor and what it returns.

- Read typed values and column metadata from a cursor.

- Recognise and avoid the common cursor errors.

Step 1. Create Lab07Activity. Layout spec: btnNav (Button, “Navigation”), btnCols (Button, “Columns and types”), btnEdge (Button, “Edge cases”), tvLog (TextView inside a ScrollView). It reuses StudentDbAdapter from Lab 6.

Step 2. Before you run anything, write down your prediction for every line printed by navigationDemo() (five rows are seeded: positions 0 to 4).

```kotlin
class Lab07Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab07Binding
    private lateinit var db: StudentDbAdapter
    private val log = StringBuilder()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab07Binding.inflate(layoutInflater)
        setContentView(b.root)
        db = StudentDbAdapter(this)
        if (db.count() == 0L) {
            db.insert("Abel", "CS", 20, 3.4);  db.insert("Bethlehem", "IT", 21, 3.8)
            db.insert("Chala", "SE", 22, 2.9); db.insert("Dawit", "CS", 19, 3.1)
            db.insert("Eden", "IS", 23, 3.6)
        }
        b.btnNav.setOnClickListener { navigationDemo() }
        b.btnCols.setOnClickListener { columnDemo() }
        b.btnEdge.setOnClickListener { edgeDemo() }
    }

    private fun line(s: String) { log.appendLine(s); b.tvLog.text = log }

    private fun navigationDemo() {
        log.clear()
        db.getAll().use { c ->
            line("rows=${c.count}  position=${c.position}  isBeforeFirst=${c.isBeforeFirst}")
            line("moveToFirst()    -> ${c.moveToFirst()}  pos=${c.position}")
            line("moveToNext()     -> ${c.moveToNext()}  pos=${c.position}")
            line("moveToLast()     -> ${c.moveToLast()}  pos=${c.position}")
            line("moveToNext()     -> ${c.moveToNext()}  isAfterLast=${c.isAfterLast}")
            line("moveToPrevious() -> ${c.moveToPrevious()}  pos=${c.position}")
            line("moveToFirst()    -> ${c.moveToFirst()}")
            line("move(2)          -> ${c.move(2)}  pos=${c.position}")
            line("move(-1)         -> ${c.move(-1)}  pos=${c.position}")
            line("move(-10)        -> ${c.move(-10)}  isBeforeFirst=${c.isBeforeFirst}")
            line("isClosed (still open) = ${c.isClosed}")
        }
    }

    private fun columnDemo() {
        log.clear()
        db.getAll().use { c ->
            line("columnCount = ${c.columnCount}")
            c.moveToFirst()                                   // getType needs a valid row
            for (i in 0 until c.columnCount)
                line("[$i] ${c.getColumnName(i)}  type=${typeName(c.getType(i))}")
            line("getColumnIndex(\"gpa\")  = ${c.getColumnIndex("gpa")}")
            line("getColumnIndex(\"nope\") = ${c.getColumnIndex("nope")}  (-1 = not found)")
            line("row 0: ${c.getLong(0)} | ${c.getString(1)} | ${c.getString(2)} | ${c.getInt(3)} | ${c.getFloat(4)} | ${c.getDouble(4)}")
        }
    }

    private fun typeName(t: Int) = when (t) {
        Cursor.FIELD_TYPE_NULL -> "NULL"
        Cursor.FIELD_TYPE_INTEGER -> "INTEGER"
        Cursor.FIELD_TYPE_FLOAT -> "FLOAT"
        Cursor.FIELD_TYPE_STRING -> "STRING"
        Cursor.FIELD_TYPE_BLOB -> "BLOB"
        else -> "?"
    }

    private fun edgeDemo() {
        log.clear()
        db.search("zzzz").use { c -> line("empty result: count=${c.count}, moveToFirst()=${c.moveToFirst()}") }
        db.getAll().use { c ->
            try { c.getString(1) } catch (e: Exception) { line("read before moveToFirst -> ${e.javaClass.simpleName}") }
        }
        val closed = db.getAll().also { it.close() }
        line("after close(): isClosed=${closed.isClosed}")
        try { closed.moveToFirst() } catch (e: Exception) { line("use after close -> ${e.javaClass.simpleName}") }
    }
}
```

Step 3. Run Navigation and compare with your predictions. Record every line where you were wrong and explain why.

Step 4. Run Columns and types. Which getXxx() did you use for each column and why? What does getColumnIndex("nope") return, and why is getColumnIndexOrThrow safer in production code?

Step 5. Run Edge cases and note each exception name.

Step 6. Optional challenge: inserting many rows one by one is slow because each insert is its own transaction. Insert 1,000 rows with and without a transaction and compare the time:

```kotlin
val w = DBHelper(this).writableDatabase
w.beginTransaction()
try {
    repeat(1000) { i -> w.insert(DBHelper.TABLE, null, ContentValues().apply { put(DBHelper.COL_NAME, "Bulk $i") }) }
    w.setTransactionSuccessful()
} finally { w.endTransaction() }
```

Checkpoint: you can explain, without running anything, what moveToNext() returns at the last row and why moveToFirst() on an empty cursor is false.

Questions

- Why is looping with while (c.moveToNext()) correct when the cursor starts at position -1?

- Which exception occurs when you read a column before positioning the cursor?

- Cursors load rows as needed instead of all at once. Why does that matter for a table with 100,000 rows?

### Lab 8   Room, the Recommended Database Layer

Time: 75 min · Covers: Room as the recommended database, entities, DAOs, compile-time checking, coroutines and Flow, comparison with raw SQLite.

Objectives

- Replace the hand-written helper and adapter with Room.

- Observe a database as a Flow so the list updates itself.

- Explain what Room checks for you.

Step 1. Add Room. Room's annotation processor runs through KSP. In app/build.gradle.kts add the plugin and dependencies. In the project-level build.gradle.kts declare the same plugin with apply false. Pick the KSP release that matches your Kotlin version (find your Kotlin version in gradle/libs.versions.toml; the KSP releases are listed on GitHub at google/ksp). Sync when done.

```kotlin
// project-level build.gradle.kts, inside plugins { }
id("com.google.devtools.ksp") version "<KSP version for your Kotlin>" apply false

// app/build.gradle.kts
plugins { id("com.google.devtools.ksp") }          // add to the existing plugins block

dependencies {
    val room = "2.6.1"                              // or the latest stable
    implementation("androidx.room:room-runtime:$room")
    implementation("androidx.room:room-ktx:$room")
    ksp("androidx.room:room-compiler:$room")
}
```

Step 2. Entity, DAO and Database. Create RoomDb.kt.

```kotlin
@Entity(tableName = "students")
data class StudentEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val name: String,
    val dept: String,
    val age: Int,
    val gpa: Double
)

@Dao
interface StudentDao {
    @Insert suspend fun insert(s: StudentEntity): Long
    @Update suspend fun update(s: StudentEntity)
    @Delete suspend fun delete(s: StudentEntity)

    @Query("SELECT * FROM students ORDER BY name")
    fun observeAll(): Flow<List<StudentEntity>>

    @Query("SELECT * FROM students WHERE name LIKE '%' || :q || '%' ORDER BY name")
    suspend fun search(q: String): List<StudentEntity>
}

@Database(entities = [StudentEntity::class], version = 1, exportSchema = false)
abstract class AppDb : RoomDatabase() {
    abstract fun studentDao(): StudentDao

    companion object {
        @Volatile private var instance: AppDb? = null
        fun get(context: Context): AppDb = instance ?: synchronized(this) {
            instance ?: Room.databaseBuilder(context.applicationContext, AppDb::class.java, "school_room.db")
                .build().also { instance = it }
        }
    }
}
```

Step 3. Activity. Create Lab08Activity. Reuse the Lab 6 layout: inflate ActivityLab06Binding, so no new layout is needed.

```kotlin
class Lab08Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab06Binding
    private val dao by lazy { AppDb.get(this).studentDao() }
    private var shown = listOf<StudentEntity>()
    private var selected: StudentEntity? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab06Binding.inflate(layoutInflater)
        setContentView(b.root)

        b.btnAdd.setOnClickListener {
            val name = b.etName.text.toString().trim()
            if (name.isEmpty()) return@setOnClickListener
            lifecycleScope.launch { dao.insert(StudentEntity(name = name, dept = b.etDept.text.toString(), age = age(), gpa = gpa())) }
        }
        b.btnUpdate.setOnClickListener {
            val s = selected ?: return@setOnClickListener
            lifecycleScope.launch { dao.update(s.copy(name = b.etName.text.toString(), dept = b.etDept.text.toString(), age = age(), gpa = gpa())) }
        }
        b.btnDelete.setOnClickListener {
            val s = selected ?: return@setOnClickListener
            lifecycleScope.launch { dao.delete(s) }
        }
        b.btnSearch.setOnClickListener {
            lifecycleScope.launch { show(dao.search(b.etSearch.text.toString().trim())) }
        }
        b.lvStudents.setOnItemClickListener { _, _, pos, _ ->
            val s = shown[pos]; selected = s
            b.etName.setText(s.name); b.etDept.setText(s.dept)
            b.etAge.setText(s.age.toString()); b.etGpa.setText(s.gpa.toString())
        }

        // The Flow emits a new list after every change; no manual refresh() needed
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) { dao.observeAll().collect { show(it) } }
        }
    }

    private fun age() = b.etAge.text.toString().toIntOrNull() ?: 0
    private fun gpa() = b.etGpa.text.toString().toDoubleOrNull() ?: 0.0

    private fun show(list: List<StudentEntity>) {
        shown = list
        b.lvStudents.adapter = ArrayAdapter(this, android.R.layout.simple_list_item_1,
            list.map { "${it.id}. ${it.name} | ${it.dept} | age ${it.age} | GPA ${it.gpa}" })
        b.tvCount.text = "Rows: ${list.size}"
    }
}
```

Step 4. Run and repeat the Lab 6 test plan. Notice that adding or deleting updates the list on its own.

Step 5. Experiments.

- Main-thread rule: add @Insert fun insertBlocking(s: StudentEntity): Long (no suspend) to the DAO and call it directly from a click handler. Room throws IllegalStateException because database access on the main thread is blocked by default. Remove it afterwards.

- Compile-time SQL checking: change SELECT to SELEC in one @Query and build. The error appears at build time, not when a user taps a button. Fix it.

- Open Database Inspector and confirm the table students in school_room.db looks like the one from Lab 6.

Checkpoint: CRUD works and the list updates without a refresh() call.

Questions

- Complete a comparison table for Lab 6 vs Lab 8: lines of code you wrote, where SQL mistakes are found, threading rules, how the UI learns about changes.

- Why is a single AppDb instance shared (the get() function)?

- Where in the lecture's storage-type table does Room sit, and who can access its data?

## Part II   Chapter 7: Location and Map

### Project B setup (do once)

Step B1. Create a new project LocationLabs (package com.example.locationlabs, Empty Views Activity, Kotlin, Minimum SDK API 30). Enable ViewBinding and create the lab-menu MainActivity exactly as in Steps A2 to A4.

Step B2. Add the location and maps libraries in app/build.gradle.kts (use the latest versions) and sync.

```kotlin
dependencies {
    implementation("com.google.android.gms:play-services-location:21.3.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-play-services:1.8.1")  // lets you write task.await()
    implementation("com.google.android.gms:play-services-maps:19.0.0")              // used from Lab 15
}
```

Step B3. Create Util.kt with permission helpers used by many labs.

```kotlin
fun Context.granted(permission: String) =
    ContextCompat.checkSelfPermission(this, permission) == PackageManager.PERMISSION_GRANTED

fun Context.hasFine() = granted(Manifest.permission.ACCESS_FINE_LOCATION)
fun Context.hasCoarse() = granted(Manifest.permission.ACCESS_COARSE_LOCATION)
fun Context.hasAnyLocation() = hasFine() || hasCoarse()
```

Step B4. Give the emulator a position. Click “⋮” on the emulator toolbar → Location → Single points, type latitude 9.6767 and longitude 39.5330 (Debre Berhan) and press Set Location. Open the Google Maps app once: the blue dot should be at that place. If Maps asks to update Google Play services, accept.

Step B5. Physical device (recommended). Enable Developer options, turn on USB debugging, connect the phone and select it in the device list. Labs 12, 16 and 17 give far more interesting results outdoors.

### Lab 9   Location Permissions Done Right

Time: 60 min · Covers: location as sensitive data, manifest declarations, runtime permission checks, precise vs approximate (Android 12+), foreground vs background access, permission best practices.

Objectives

- Declare and request location permissions correctly and in context.

- Make a feature work with approximate location and handle permanent denial.

- Predict which permissions you hold after each choice in the system dialog.

Step 1. Manifest. Add the permissions (the lecture's slide 20). Declare COARSE always; FINE only because a feature needs precision. Later labs add background and foreground-service permissions when they need them.

```kotlin
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

Step 2. Create Lab09Activity with this layout spec.
| Id | View | Notes |
| --- | --- | --- |
| tvStatus | TextView | shows current FINE / COARSE state |
| btnFind | Button | “Pharmacies near me” |
| btnSettings | Button | “Open app settings”, visibility=gone |
| tvLog | TextView | inside a ScrollView |

Step 3. Add the code. Note that permission is requested only when the user taps the feature (ask in context), after a plain-language explanation (explain first), and that both COARSE and FINE are requested together, which is what lets Android 12+ show the Precise/Approximate choice.

```kotlin
class Lab09Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab09Binding

    private val launcher = registerForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { result ->
        val fine = result[Manifest.permission.ACCESS_FINE_LOCATION] == true
        val coarse = result[Manifest.permission.ACCESS_COARSE_LOCATION] == true
        when {
            fine -> log("PRECISE granted")
            coarse -> log("APPROXIMATE only: the feature must still work")
            else -> onDenied()
        }
        refreshStatus()
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab09Binding.inflate(layoutInflater)
        setContentView(b.root)
        b.btnFind.setOnClickListener { onFeatureTapped() }
        b.btnSettings.setOnClickListener {
            startActivity(Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS, Uri.fromParts("package", packageName, null)))
        }
    }

    override fun onResume() { super.onResume(); refreshStatus() }   // the user may have changed it in Settings

    private fun onFeatureTapped() {
        if (hasAnyLocation()) {
            log("Allowed (fine=${hasFine()}, coarse=${hasCoarse()}). Searching for pharmacies...")
            return
        }
        AlertDialog.Builder(this)                                     // androidx.appcompat.app.AlertDialog
            .setTitle("Find pharmacies near you")
            .setMessage("We use your location once to list nearby pharmacies. It is not stored or shared.")
            .setPositiveButton("Continue") { _, _ ->
                launcher.launch(arrayOf(Manifest.permission.ACCESS_COARSE_LOCATION, Manifest.permission.ACCESS_FINE_LOCATION))
            }
            .setNegativeButton("Not now", null)
            .show()
    }

    private fun onDenied() {
        if (shouldShowRequestPermissionRationale(Manifest.permission.ACCESS_FINE_LOCATION)) {
            log("Denied. The feature stays off; the user can try again later.")
        } else {
            log("Permanently denied. Offer a button that opens the app's settings page.")
            b.btnSettings.visibility = View.VISIBLE
        }
    }

    private fun refreshStatus() { b.tvStatus.text = "FINE = ${hasFine()}   COARSE = ${hasCoarse()}" }
    private fun log(m: String) { b.tvLog.append(m + "\n") }
}
```

Step 4. The permission matrix. Run the app and, for each row, reset the permission first (Settings → Apps → LocationLabs → Permissions → Location → Don't allow, or in the Studio terminal adb shell pm revoke com.example.locationlabs android.permission.ACCESS_FINE_LOCATION and the same for ACCESS_COARSE_LOCATION). Tap the feature, choose the option, and record what tvStatus shows. Compare with the lecture's table.
| Dialog choice | Precision | FINE | COARSE |
| --- | --- | --- | --- |
| While using the app | Precise | ? | ? |
| While using the app | Approximate | ? | ? |
| Only this time | Precise | ? | ? |
| Only this time | Approximate | ? | ? |
| Deny | (any) | ? | ? |

Expected: precise grants give FINE + COARSE; approximate gives COARSE only; deny gives neither.

Step 5. Revocation and one-time access. (a) Grant “Only this time”, leave the app (Home) for a minute, return, and read the status. (b) With the app running, revoke the permission in Settings and return. What happened to your process?

Step 6. Best-practice audit. Mark where each practice from the lecture is satisfied in your code. If one is missing, add it.
| Practice | Where in your code | Done |
| --- | --- | --- |
| Ask in context (never at launch) |  |  |
| Ask for less (prefer coarse / one-time) |  |  |
| Explain first, in plain words |  |  |
| Support approximate (test with it) |  |  |
| Handle denial (Settings button) |  |  |
| Background access is a separate request | Lab 16 |  |

Step 7. Discussion: Android 17 location button. The lecture describes a Jetpack-library button for one-time precise location that falls back to the normal prompt on Android 16 and below. Look up its current name and usage on developer.android.com, and write when you would use it instead of requesting FINE location.

Checkpoint: your matrix matches the expected values and permanent denial reveals the Settings button.

Questions

- Why must your feature keep working when the user chooses Approximate?

- Why is requesting location at app launch bad practice (name two reasons)?

- For each, name the access level needed: pharmacies near me, live blue dot while the screen is on, navigation while using other apps, family location sharing, arrival reminder.

- A free torch app asks for location “to improve your experience”. Which lecture principles does it violate?

### Lab 10   Getting a Fix: Last Location, Current Location and the Location Class

Time: 60 min · Covers: FusedLocationProviderClient, getLastLocation(), current fix, the Location class properties and their hasXxx() checks, accuracy as an input, stale and mock data, time to first fix.

Objectives

- Obtain a cached and a fresh location with the Fused Location Provider.

- Read every property of Location and judge whether a fix can be trusted.

- Apply the UX rule: show the last known position with its age, then refine.

Step 1. Add these helpers to Util.kt.

```kotlin
fun Location.ageSeconds(): Long = (SystemClock.elapsedRealtimeNanos() - elapsedRealtimeNanos) / 1_000_000_000

fun Location.mocked(): Boolean =
    if (Build.VERSION.SDK_INT >= 31) isMock else @Suppress("DEPRECATION") isFromMockProvider

fun describe(l: Location): String = buildString {
    appendLine("lat, lng : ${l.latitude}, ${l.longitude}")
    appendLine("accuracy : " + if (l.hasAccuracy()) "±${l.accuracy} m (68% confidence)" else "n/a")
    appendLine("altitude : " + if (l.hasAltitude()) "${l.altitude} m" else "n/a")
    appendLine("speed    : " + if (l.hasSpeed()) "${l.speed} m/s" else "n/a")
    appendLine("bearing  : " + if (l.hasBearing()) "${l.bearing}°" else "n/a")
    appendLine("provider : ${l.provider}")
    appendLine("age      : ${l.ageSeconds()} s")
    appendLine("UTC time : ${Instant.ofEpochMilli(l.time)}")
    append("isMock   : ${l.mocked()}")
}

// Accuracy is an input to your logic: decide whether a fix is good enough
fun verdict(l: Location, maxAgeSec: Long = 30, maxAccuracyM: Float = 50f): String = when {
    l.mocked() -> "REJECT: mock location"
    l.ageSeconds() > maxAgeSec -> "REJECT: stale (${l.ageSeconds()} s old)"
    !l.hasAccuracy() || l.accuracy > maxAccuracyM -> "REJECT: too inaccurate (±${l.accuracy} m)"
    else -> "OK to use"
}
```

Step 2. Create Lab10Activity. Layout spec: btnLast (“Last known”), btnCurrent (“Current fix”), btnBoth (“Last, then refine”), tvLast, tvCurrent (TextViews, monospace, inside a ScrollView).

```kotlin
class Lab10Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab10Binding
    private val client by lazy { LocationServices.getFusedLocationProviderClient(this) }
    private var cts: CancellationTokenSource? = null
    private var pending: (() -> Unit)? = null

    private val permLauncher = registerForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { r ->
        if (r.values.any { it }) pending?.invoke() else b.tvCurrent.text = "Permission denied. Nothing to show."
        pending = null
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab10Binding.inflate(layoutInflater)
        setContentView(b.root)
        b.btnLast.setOnClickListener { withPermission { getLast() } }
        b.btnCurrent.setOnClickListener { withPermission { getCurrent() } }
        b.btnBoth.setOnClickListener { withPermission { getLast(); getCurrent() } }
    }

    override fun onStop() { cts?.cancel(); super.onStop() }

    private fun withPermission(action: () -> Unit) {
        if (hasAnyLocation()) action() else {
            pending = action
            permLauncher.launch(arrayOf(Manifest.permission.ACCESS_COARSE_LOCATION, Manifest.permission.ACCESS_FINE_LOCATION))
        }
    }

    @SuppressLint("MissingPermission")
    private fun getLast() {
        client.lastLocation.addOnSuccessListener { loc ->      // cached: instant but may be null or stale
            b.tvLast.text = if (loc == null) "LAST KNOWN: null (the cache is empty)"
            else "LAST KNOWN (cached)\n${describe(loc)}\nverdict : ${verdict(loc)}"
        }
    }

    @SuppressLint("MissingPermission")
    private fun getCurrent() {
        val priority = if (hasFine()) Priority.PRIORITY_HIGH_ACCURACY else Priority.PRIORITY_BALANCED_POWER_ACCURACY
        val t0 = SystemClock.elapsedRealtime()
        b.tvCurrent.text = "Requesting a fresh fix..."
        cts?.cancel()
        cts = CancellationTokenSource()
        client.getCurrentLocation(priority, cts!!.token).addOnSuccessListener { loc ->
            val ms = SystemClock.elapsedRealtime() - t0
            b.tvCurrent.text = if (loc == null) "No location available right now"
            else "FRESH FIX after $ms ms\n${describe(loc)}\nverdict : ${verdict(loc)}"
        }
    }
}
```

Step 3. Experiments. Record results in your report.
| # | Experiment | What to observe |
| --- | --- | --- |
| 1 | Fresh emulator (or reboot it), tap Last known | Often null; why? |
| 2 | Set Debre Berhan in Extended Controls, tap Current fix | Coordinates, accuracy, provider, time taken |
| 3 | Wait two minutes, tap Last known | age has grown; the verdict flips to stale |
| 4 | Grant Approximate only, repeat 2 | Blurred coordinates and a much larger accuracy value |
| 5 | Switch device Location off in quick settings, tap Current fix | No location; which message do you show a user? |
| 6 | Tap Last, then refine | Instant stale value first, then the fresh one |

Step 4. Apply the lecture's rule. “A 30 m arrival check is meaningless if the fix says ±80 m.” Change verdict() to use maxAccuracyM = 30f. Using experiment 4 results, explain what an arrival-detection feature should do when the fix is rejected.

Checkpoint: the Both button shows the cached fix with an age, followed by the refreshed fix.

Questions

- Name the four things a fix consists of (position, uncertainty, age, source) and where you see each in the output.

- Why can lastLocation be null? Why can it be wrong even when it is not null?

- Why compute age from elapsedRealtimeNanos rather than from time?

- The UX rule says never block the app on the first fix. What do you show while waiting?

### Lab 11   Continuous Updates, Priorities and the Battery Budget

Time: 70 min · Covers: LocationRequest, priority levels, interval and minimum displacement, LocationCallback, onLocationAvailability, removeLocationUpdates, battery levers, testing with routes.

Objectives

- Request periodic updates and stop them at the right time.

- Measure how priority, interval and displacement change the number of updates.

- Map each battery lever from the lecture to a line of code.

Step 1. Create Lab11Activity. Layout spec:
| Id | View | Notes |
| --- | --- | --- |
| rgPriority | RadioGroup | children rbHigh (checked), rbBalanced, rbLow, rbPassive |
| etInterval | EditText | number, default text 5000 (ms) |
| etDistance | EditText | number, default text 0 (m) |
| btnStart, btnStop | Button | Start, Stop |
| tvAvail | TextView | availability status |
| tvLog | TextView | inside a ScrollView |

Step 2. Add the code.

```kotlin
class Lab11Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab11Binding
    private val client by lazy { LocationServices.getFusedLocationProviderClient(this) }
    private var updates = 0
    private var startedAt = 0L
    private var running = false

    private val callback = object : LocationCallback() {
        override fun onLocationResult(result: LocationResult) {
            for (l in result.locations) {
                updates++
                val t = (SystemClock.elapsedRealtime() - startedAt) / 1000
                b.tvLog.append("#$updates t=${t}s ${"%.5f".format(l.latitude)}, ${"%.5f".format(l.longitude)} ±${l.accuracy} m ${l.provider}\n")
                Log.d("Lab11", "update #$updates")
            }
        }
        override fun onLocationAvailability(a: LocationAvailability) {
            b.tvAvail.text = if (a.isLocationAvailable) "Location available" else "Location unavailable"
        }
    }

    private val permLauncher = registerForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { r ->
        if (r.values.any { it }) start()
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab11Binding.inflate(layoutInflater)
        setContentView(b.root)
        b.btnStart.setOnClickListener { start() }
        b.btnStop.setOnClickListener { stop() }
    }

    private fun buildRequest(): LocationRequest {
        val priority = when (b.rgPriority.checkedRadioButtonId) {
            R.id.rbBalanced -> Priority.PRIORITY_BALANCED_POWER_ACCURACY
            R.id.rbLow -> Priority.PRIORITY_LOW_POWER
            R.id.rbPassive -> Priority.PRIORITY_PASSIVE
            else -> Priority.PRIORITY_HIGH_ACCURACY
        }
        val interval = b.etInterval.text.toString().toLongOrNull() ?: 5000L
        val distance = b.etDistance.text.toString().toFloatOrNull() ?: 0f
        return LocationRequest.Builder(priority, interval)
            .setMinUpdateIntervalMillis(interval / 2)      // fastest rate we accept
            .setMinUpdateDistanceMeters(distance)          // minimum displacement
            .build()
    }

    @SuppressLint("MissingPermission")
    private fun start() {
        if (!hasAnyLocation()) {
            permLauncher.launch(arrayOf(Manifest.permission.ACCESS_COARSE_LOCATION, Manifest.permission.ACCESS_FINE_LOCATION))
            return
        }
        if (running) stop()
        updates = 0; startedAt = SystemClock.elapsedRealtime(); b.tvLog.text = ""
        client.requestLocationUpdates(buildRequest(), callback, Looper.getMainLooper())
        running = true
    }

    private fun stop() {
        client.removeLocationUpdates(callback)
        running = false
    }
}
```

Step 3. A walking route. Save the following as walk.gpx on your computer. In the emulator: Extended Controls → Location → Routes → import the file, then press Play route. (Each point is about 120 m from the previous one.)

```kotlin
<?xml version="1.0" encoding="UTF-8"?>
<gpx version="1.1" creator="lab" xmlns="http://www.topografix.com/GPX/1/1">
  <trk><name>Debre Berhan walk</name><trkseg>
    <trkpt lat="9.6767" lon="39.5330"><ele>2800</ele><time>2026-01-01T08:00:00Z</time></trkpt>
    <trkpt lat="9.6776" lon="39.5336"><ele>2800</ele><time>2026-01-01T08:00:10Z</time></trkpt>
    <trkpt lat="9.6785" lon="39.5342"><ele>2801</ele><time>2026-01-01T08:00:20Z</time></trkpt>
    <trkpt lat="9.6794" lon="39.5348"><ele>2801</ele><time>2026-01-01T08:00:30Z</time></trkpt>
    <trkpt lat="9.6803" lon="39.5354"><ele>2802</ele><time>2026-01-01T08:00:40Z</time></trkpt>
    <trkpt lat="9.6812" lon="39.5360"><ele>2802</ele><time>2026-01-01T08:00:50Z</time></trkpt>
    <trkpt lat="9.6821" lon="39.5366"><ele>2803</ele><time>2026-01-01T08:01:00Z</time></trkpt>
    <trkpt lat="9.6830" lon="39.5372"><ele>2803</ele><time>2026-01-01T08:01:10Z</time></trkpt>
  </trkseg></trk>
</gpx>
```

Step 4. Measure. For each row, replay the route, press Start, let it run 60 seconds, press Stop, and record the number of updates.
| # | Priority | Interval (ms) | Min distance (m) | Updates in 60 s |
| --- | --- | --- | --- | --- |
| 1 | High accuracy | 2000 | 0 |  |
| 2 | High accuracy | 5000 | 0 |  |
| 3 | High accuracy | 5000 | 100 |  |
| 4 | Balanced | 10000 | 0 |  |
| 5 | Passive | 5000 | 0 | (Google Maps closed) |
| 6 | Passive | 5000 | 0 | (start navigation in Google Maps first) |

Step 5. Lifecycle bug. Start updates, press Home, and watch Logcat (filter Lab11). The updates continue while your app is invisible, which wastes battery. Fix it by stopping when the screen leaves:

```kotlin
override fun onStop() { if (running) stop(); super.onStop() }
```

Step 6. Challenge: batching. Add .setMaxUpdateDelayMillis(interval * 3) to the request. The system may now hold fixes and deliver several in one onLocationResult call. Print result.locations.size.

Checkpoint: rows 1–6 are filled in and updates stop when you leave the screen.

Questions

- Complete the lever table: for each lever in the lecture (lower priority, longer interval, minimum displacement, batching, stop when the screen leaves, pause when stationary, geofence as wake-up trigger) name the line of code, or say which lab implements it.

- Why does PRIORITY_PASSIVE produce nothing in row 5 but something in row 6?

- Choose LocationRequest settings for (a) a weather app, (b) a run tracker, (c) a taxi driver app. Justify using the lecture's “location budget” table.

- On many budget phones aggressive battery managers kill background work. How would you test for that?

### Lab 12   Positioning Technologies Explorer

Time: 75 min · Covers: GNSS constellations, time to first fix and assisted GNSS, framework providers vs Fused, Wi-Fi RTT, BLE, UWB, motion sensors, why positions are wrong. Best done on a physical phone, outdoors and indoors.

Objectives

- See the satellites your phone uses and measure time to first fix.

- Compare GPS and network providers using the framework LocationManager.

- Discover which indoor-positioning technologies your device supports.

Step 1. Create Lab12Activity. Layout spec: btnGnss (“GNSS status”), btnProviders (“Compare providers”), btnFeatures (“Hardware features”), btnSensors (“Live sensors”), tvGnss, tvInfo, tvLive (TextViews inside a ScrollView).

Step 2. Add the code.

```kotlin
class Lab12Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab12Binding
    private val lm by lazy { getSystemService(LocationManager::class.java) }
    private val sm by lazy { getSystemService(SensorManager::class.java) }
    private var gnssOn = false
    private var sensorsOn = false
    private val gpsListener = LocationListener { /* receiving fixes keeps the GNSS engine running */ }

    private val permLauncher = registerForActivityResult(ActivityResultContracts.RequestPermission()) { ok ->
        if (ok) startGnss() else b.tvGnss.text = "Fine location is required for GNSS status"
    }

    private val gnssCallback = object : GnssStatus.Callback() {
        override fun onSatelliteStatusChanged(status: GnssStatus) {
            val per = sortedMapOf<String, Int>()
            var used = 0
            for (i in 0 until status.satelliteCount) {
                val name = constellation(status.getConstellationType(i))
                per[name] = (per[name] ?: 0) + 1
                if (status.usedInFix(i)) used++
            }
            b.tvGnss.text = "Satellites visible: ${status.satelliteCount}, used in fix: $used\n" +
                per.entries.joinToString("\n") { "${it.key}: ${it.value}" }
        }
        override fun onFirstFix(ttffMillis: Int) { b.tvInfo.text = "Time to first fix (TTFF) = $ttffMillis ms" }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab12Binding.inflate(layoutInflater)
        setContentView(b.root)
        b.btnGnss.setOnClickListener { if (hasFine()) startGnss() else permLauncher.launch(Manifest.permission.ACCESS_FINE_LOCATION) }
        b.btnProviders.setOnClickListener { if (hasFine()) compareProviders() else permLauncher.launch(Manifest.permission.ACCESS_FINE_LOCATION) }
        b.btnFeatures.setOnClickListener { showFeatures() }
        b.btnSensors.setOnClickListener { startSensors() }
    }

    override fun onStop() {
        if (gnssOn) { lm.unregisterGnssStatusCallback(gnssCallback); lm.removeUpdates(gpsListener); gnssOn = false }
        if (sensorsOn) { sm.unregisterListener(sensorListener); sensorsOn = false }
        super.onStop()
    }

    private fun constellation(t: Int) = when (t) {
        GnssStatus.CONSTELLATION_GPS -> "GPS (USA)"
        GnssStatus.CONSTELLATION_GLONASS -> "GLONASS (Russia)"
        GnssStatus.CONSTELLATION_GALILEO -> "Galileo (EU)"
        GnssStatus.CONSTELLATION_BEIDOU -> "BeiDou (China)"
        GnssStatus.CONSTELLATION_QZSS -> "QZSS (Japan)"
        GnssStatus.CONSTELLATION_IRNSS -> "NavIC (India)"
        GnssStatus.CONSTELLATION_SBAS -> "SBAS (augmentation)"
        else -> "Other"
    }

    @SuppressLint("MissingPermission")
    private fun startGnss() {
        if (gnssOn) return
        lm.registerGnssStatusCallback(ContextCompat.getMainExecutor(this), gnssCallback)
        lm.requestLocationUpdates(LocationManager.GPS_PROVIDER, 1000L, 0f, gpsListener)
        gnssOn = true
        b.tvGnss.text = "Waiting for satellites..."
    }

    // Framework API: YOU choose the provider (slide: LocationManager vs Fused)
    @SuppressLint("MissingPermission")
    private fun compareProviders() {
        b.tvInfo.text = ""
        for (p in listOf(LocationManager.GPS_PROVIDER, LocationManager.NETWORK_PROVIDER)) {
            if (!lm.allProviders.contains(p) || !lm.isProviderEnabled(p)) { b.tvInfo.append("$p: not available\n"); continue }
            val t0 = SystemClock.elapsedRealtime()
            lm.getCurrentLocation(p, null, ContextCompat.getMainExecutor(this)) { loc ->
                val ms = SystemClock.elapsedRealtime() - t0
                b.tvInfo.append(if (loc == null) "$p: no fix after $ms ms\n" else "$p: ±${loc.accuracy} m after $ms ms\n")
            }
        }
    }

    private fun showFeatures() {
        val pm = packageManager
        val sb = StringBuilder()
        sb.appendLine("GNSS hardware : ${pm.hasSystemFeature(PackageManager.FEATURE_LOCATION_GPS)}")
        val hasRtt = pm.hasSystemFeature(PackageManager.FEATURE_WIFI_RTT)
        sb.appendLine("Wi-Fi RTT     : $hasRtt")
        if (hasRtt) sb.appendLine("  RTT available now: ${getSystemService(WifiRttManager::class.java).isAvailable}")
        sb.appendLine("Bluetooth LE  : ${pm.hasSystemFeature(PackageManager.FEATURE_BLUETOOTH_LE)}")
        sb.appendLine("UWB           : ${pm.hasSystemFeature("android.hardware.uwb")}")
        listOf("Accelerometer" to Sensor.TYPE_ACCELEROMETER, "Gyroscope" to Sensor.TYPE_GYROSCOPE,
            "Magnetometer" to Sensor.TYPE_MAGNETIC_FIELD, "Barometer" to Sensor.TYPE_PRESSURE)
            .forEach { (n, t) -> sb.appendLine("$n: ${sm.getDefaultSensor(t) != null}") }
        b.tvInfo.text = sb
    }

    private val sensorListener = object : SensorEventListener {
        override fun onSensorChanged(e: SensorEvent) {
            when (e.sensor.type) {
                Sensor.TYPE_ACCELEROMETER -> b.tvLive.text = "Accelerometer x=%.1f y=%.1f z=%.1f m/s²".format(e.values[0], e.values[1], e.values[2])
                Sensor.TYPE_PRESSURE -> {
                    val alt = SensorManager.getAltitude(SensorManager.PRESSURE_STANDARD_ATMOSPHERE, e.values[0])
                    b.tvInfo.text = "Barometer %.1f hPa -> about %.0f m (standard atmosphere)".format(e.values[0], alt)
                }
            }
        }
        override fun onAccuracyChanged(s: Sensor?, accuracy: Int) {}
    }

    private fun startSensors() {
        if (sensorsOn) return
        sm.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)?.let { sm.registerListener(sensorListener, it, SensorManager.SENSOR_DELAY_UI) }
        sm.getDefaultSensor(Sensor.TYPE_PRESSURE)?.let { sm.registerListener(sensorListener, it, SensorManager.SENSOR_DELAY_UI) }
        sensorsOn = true
    }
}
```

Step 3. Satellite field test (physical phone). Press GNSS status and record, for each place, the visible satellites, satellites used in fix, constellations present, and TTFF. Turn Location off and on again between places to force a restart.
| Place | Visible | Used | Constellations | TTFF | Accuracy |
| --- | --- | --- | --- | --- | --- |
| Open sky outdoors |  |  |  |  |  |
| Next to a window indoors |  |  |  |  |  |
| Inside a building, away from windows |  |  |  |  |  |
| Between tall buildings (urban canyon) if available |  |  |  |  |  |

Step 4. Providers. Press Compare providers outdoors and then indoors. Which provider is faster? Which is more accurate? Which one disappears indoors?

Step 5. Features and sensors. Press Hardware features and Live sensors. Record which indoor-positioning technologies your phone supports. Move the phone and watch the accelerometer. On the emulator use Extended Controls → Virtual sensors.

Step 6. Technology selection. Using the lecture's comparison table, choose the best positioning technology for each case and justify it: (a) finding the radiology department inside a large hospital, (b) a car in a long tunnel, (c) which shop a visitor stands in front of, (d) a quick first guess before GPS has a fix, (e) a lost item within centimetres.

Step 7. Challenge: dead reckoning. Use accelerometer plus magnetometer to estimate motion for a few seconds, then explain why the estimate drifts and when a good GNSS or Wi-Fi fix corrects it.

Checkpoint: you have a filled field-test table and you can explain why indoor accuracy is poor with GNSS.

Questions

- Does GPS use mobile data? Explain the difference between receiving satellite signals and assisted GNSS.

- Explain “hot start” and “cold start”, and why the UX rule is to show the last known position first.

- Match each cause of error to a place where you saw it: multipath, urban canyon, indoor attenuation, poor geometry (high DOP).

- Why is the fused provider the default choice, and when must you fall back to LocationManager?

### Lab 13   Coordinates, Distance, Bearing and Precision

Time: 60 min · Covers: latitude and longitude, decimal degrees vs DMS, Location.distanceTo/bearingTo/distanceBetween, how many decimals you need, lat/lng order, datums, addressing without addresses. No permissions needed.

Objectives

- Compute straight-line distance and bearing between two coordinates.

- Quantify how many decimal places are needed for a given precision.

- Catch bad coordinate data (swapped order, out of range, outside the country) on day one.

Step 1. Create Lab13Activity. Layout spec: btnDistance, btnPrecision, btnDms, btnValidate (Buttons) and tvOut (TextView, monospace, in a ScrollView).

Step 2. Add the code.

```kotlin
class Lab13Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab13Binding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab13Binding.inflate(layoutInflater)
        setContentView(b.root)
        b.btnDistance.setOnClickListener { distanceDemo() }
        b.btnPrecision.setOnClickListener { precisionDemo() }
        b.btnDms.setOnClickListener {
            b.tvOut.text = "${toDms(9.6767, 'N', 'S')}, ${toDms(39.5330, 'E', 'W')}"
        }
        b.btnValidate.setOnClickListener { validateDemo() }
    }

    // ---- A. distance and bearing (straight line / great circle, NOT road distance) ----
    private fun distanceDemo() {
        val debreBerhan = Location("manual").apply { latitude = 9.6767; longitude = 39.5330 }
        val addis = Location("manual").apply { latitude = 9.0300; longitude = 38.7400 }
        val meters = debreBerhan.distanceTo(addis)
        val bearing = debreBerhan.bearingTo(addis)                       // -180..180
        val out = FloatArray(1)
        Location.distanceBetween(9.6767, 39.5330, 9.0300, 38.7400, out)  // static form
        b.tvOut.text = "distanceTo        : %.1f km\nbearingTo         : %.1f° (compass %.1f°)\ndistanceBetween   : %.1f km"
            .format(meters / 1000, bearing, (bearing + 360) % 360, out[0] / 1000)
    }

    // ---- B. how many decimals? ----
    private fun precisionDemo() {
        val lat = 9.6767; val lng = 39.5330
        val sb = StringBuilder("decimals  error after rounding\n")
        for (d in 0..6) {
            val f = 10.0.pow(d)
            val r = FloatArray(1)
            Location.distanceBetween(lat, lng, round(lat * f) / f, round(lng * f) / f, r)
            sb.appendLine("%d         %.2f m".format(d, r[0]))
        }
        b.tvOut.text = sb
    }

    // ---- C. decimal degrees -> degrees, minutes, seconds ----
    private fun toDms(value: Double, positive: Char, negative: Char): String {
        val hemisphere = if (value >= 0) positive else negative
        val a = abs(value)
        var deg = a.toInt()
        val minFull = (a - deg) * 60
        var min = minFull.toInt()
        var sec = ((minFull - min) * 60).roundToInt()
        if (sec == 60) { sec = 0; min++ }
        if (min == 60) { min = 0; deg++ }
        return "$deg°$min′$sec″ $hemisphere"
    }

    // ---- D. catch bad data ----
    private fun isValid(lat: Double, lng: Double) = lat in -90.0..90.0 && lng in -180.0..180.0
    private fun isInEthiopia(lat: Double, lng: Double) = lat in 3.0..15.0 && lng in 33.0..48.0   // rough box

    private fun validateDemo() {
        val shops = listOf(
            "Shop A" to (9.6770 to 39.5335),
            "Shop B" to (39.5340 to 9.6780),    // lng, lat swapped (GeoJSON order!)
            "Shop C" to (9.6755 to 39.5310),
            "Shop D" to (0.0 to 0.0),           // missing data became zeros
            "Shop E" to (96.70 to 39.50)        // typo
        )
        b.tvOut.text = shops.joinToString("\n") { (name, p) ->
            val (lat, lng) = p
            val verdict = when {
                !isValid(lat, lng) -> "REJECT: out of range"
                !isInEthiopia(lat, lng) -> "REJECT: valid but outside Ethiopia"
                else -> "ok"
            }
            "$name ($lat, $lng): $verdict"
        }
    }
}
```

Step 3. Check your results. For A, the straight-line distance should be about 113 km and the bearing about −129.5° (= 230.5°, south-west). For C, 9.6767 should print 9°40′36″ N and 39.5330 should print 39°31′59″ E, as in the lecture.

Step 4. Precision table. Run B and copy the output. Compare it with the lecture's table (0 decimals ≈ 111 km, 3 decimals ≈ 110 m, 5 decimals ≈ 1.1 m, 6 decimals beyond phone accuracy). Rounding error is at most about half the cell size, so your numbers will be smaller.

Step 5. The ordering trap. Android and Maps use (lat, lng); GeoJSON uses [lng, lat]. Create LatLng(39.5330, 9.6767) and show it later on the map in Lab 15. Which part of the world is it, and why is it a common bug?

Step 6. Addressing without addresses. A delivery driver must find a house that has no street address. List the fields your database table should hold, then write the CREATE TABLE delivery_points statement in the style of Lab 6. Only then compare with this reference from the lecture:

- coordinates (lat, lng) with accuracy and source (GPS fix or a pin the customer dropped), and a timestamp

- a Plus Code, a landmark description, a gate or entrance note, a photo, and a contact phone

- let the customer drag the pin to confirm it: a confirmed pin beats a guessed address

- store the canonical coordinate, not the place name string (spellings and scripts vary)

Step 7. Datums (discussion). WGS 84 is used by GPS, Android and Google Maps. Map tiles use Web Mercator (EPSG:3857). UTM zones 36N to 38N cover Ethiopia and measure in metres. Older Ethiopian cadastral data may use the Adindan datum. Explain what goes wrong if you plot Adindan coordinates as if they were WGS 84, and what you must do first.

Checkpoint: A, B, C and D produce the expected output, and your delivery_points schema has at least the eight lecture fields.

Questions

- Why is distanceTo() not the distance a taxi would drive? What do you need for road distance?

- How many decimal places are enough to identify (a) a town, (b) a building, (c) an entrance? Why is a 7th decimal pointless on a phone?

- Which validation checks would you run on every coordinate imported from a web service before trusting it?

- Why store coordinates instead of addresses?

### Lab 14   Geocoder: Between Coordinates and Human-Readable Places

Time: 45 min · Covers: geocoding and reverse geocoding, Geocoder, address fields, threading, regional coverage, Plus Codes and landmarks.

Objectives

- Convert a place name to coordinates and a coordinate to an address.

- Keep the call off the main thread on every Android version.

- Measure how reliable the geocoder is for local Ethiopian places.

Step 1. Create Lab14Activity. Layout spec: etAddress, btnForward (“Address → coordinates”), etLat, etLng (inputType numberDecimal with sign), btnReverse (“Coordinates → address”), tvOut.

Step 2. Add the code. Android 13 (API 33) introduced an asynchronous listener version. The older call blocks and may use the network, so on older versions it must run on a background thread.

```kotlin
class Lab14Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab14Binding
    private lateinit var geocoder: Geocoder

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab14Binding.inflate(layoutInflater)
        setContentView(b.root)
        geocoder = Geocoder(this, Locale.getDefault())
        if (!Geocoder.isPresent()) b.tvOut.text = "No geocoder backend on this device"
        b.etAddress.setText("Debre Berhan University, Ethiopia")
        b.etLat.setText("9.68"); b.etLng.setText("39.53")
        b.btnForward.setOnClickListener { forward(b.etAddress.text.toString()) }
        b.btnReverse.setOnClickListener {
            val lat = b.etLat.text.toString().toDoubleOrNull() ?: return@setOnClickListener
            val lng = b.etLng.text.toString().toDoubleOrNull() ?: return@setOnClickListener
            reverse(lat, lng)
        }
    }

    private fun forward(name: String) {                       // geocoding: address -> coordinates
        if (Build.VERSION.SDK_INT >= 33) {
            geocoder.getFromLocationName(name, 3, object : Geocoder.GeocodeListener {
                override fun onGeocode(addresses: MutableList<Address>) = runOnUiThread { showForward(name, addresses) }
                override fun onError(errorMessage: String?) = runOnUiThread { b.tvOut.text = "Geocoder error: $errorMessage" }
            })
        } else lifecycleScope.launch {
            val result = withContext(Dispatchers.IO) {
                try { @Suppress("DEPRECATION") geocoder.getFromLocationName(name, 3) } catch (e: IOException) { null }
            }
            if (result == null) b.tvOut.text = "Network or geocoder error" else showForward(name, result)
        }
    }

    private fun reverse(lat: Double, lng: Double) {           // reverse geocoding: coordinates -> address
        if (Build.VERSION.SDK_INT >= 33) {
            geocoder.getFromLocation(lat, lng, 1, object : Geocoder.GeocodeListener {
                override fun onGeocode(addresses: MutableList<Address>) = runOnUiThread { showReverse(addresses) }
                override fun onError(errorMessage: String?) = runOnUiThread { b.tvOut.text = "Geocoder error: $errorMessage" }
            })
        } else lifecycleScope.launch {
            val result = withContext(Dispatchers.IO) {
                try { @Suppress("DEPRECATION") geocoder.getFromLocation(lat, lng, 1) } catch (e: IOException) { null }
            }
            if (result == null) b.tvOut.text = "Network or geocoder error" else showReverse(result)
        }
    }

    private fun showForward(query: String, list: List<Address>) {
        b.tvOut.text = if (list.isEmpty()) "No result for '$query'. Geocoder coverage varies by region."
        else list.joinToString("\1\n") { a -> "${a.latitude}, ${a.longitude}\n${a.getAddressLine(0)}" }
    }

    private fun showReverse(list: List<Address>) {
        val a = list.firstOrNull()
        b.tvOut.text = if (a == null) "No address found for this point" else
            "Address line : ${a.getAddressLine(0)}\nFeature      : ${a.featureName}\nCity         : ${a.locality}\n" +
            "Region       : ${a.adminArea}\nPostal code  : ${a.postalCode}\nCountry      : ${a.countryName}"
    }
}
```

Step 3. Coverage test. Fill in the table. Run each query, record whether you got a result and whether it is correct (check on a map).
| Query | Result? | Correct? | Notes |
| --- | --- | --- | --- |
| Debre Berhan University |  |  |  |
| Bole International Airport, Addis Ababa |  |  |  |
| Debre Berhan / Debre Birhan / Debre Brehan (three spellings) |  |  |  |
| ደበረ ብርሃን (Amharic script) |  |  |  |
| A village name near you |  |  |  |
| “the blue gate behind the market” |  |  |  |

Step 4. Reverse test. Try (a) 9.68, 39.53, (b) the coordinates of your hostel or house, (c) a rural point, (d) 0, 0 in the ocean. Note which fields (locality, adminArea, postalCode) are empty.

Step 5. Failure modes. Turn on airplane mode and repeat one query. What do you show the user? Then explain why the geocoder must never be called on the main thread on older Android versions.

Step 6. Plus Codes. Open Google Maps, long-press a spot with no street address, and read its Plus Code (for example a short code with a locality). Record one for a place without an address.

Checkpoint: forward and reverse work for a well-known place, and you have a recorded list of places the geocoder cannot resolve.

Questions

- Your coverage table is the evidence: why does the lecture say to store coordinates, not address strings?

- For a place with no street address, which three items would you combine to describe it?

- In showReverse, which fields are most likely to be null in rural Ethiopia, and how does your UI cope?

### Lab 15   Google Maps SDK: Maps, Markers, Camera and Overlays

Time: 90 min · Covers: Cloud project and API key, SupportMapFragment, map types and layers, markers and info windows, camera, overlays (circle, line, polygon), points/lines/polygons, accuracy circle, choosing a map provider.

Objectives

- Embed an interactive map and control its camera, type and layers.

- Draw markers, circles, polylines and polygons.

- Show the user's position together with its accuracy circle.

Step 1. Get an API key. Go to console.cloud.google.com, create a project, open APIs & Services → Library, enable Maps SDK for Android, then Credentials → Create credentials → API key. For coursework use the Maps Demo Key as described in the lecture: no credit card, limited APIs, daily limits (the map pauses; you are not charged). If you move to a standard key you need a billing account, so set budgets and alerts first. In the console, restrict the key to Android apps with your package name and SHA-1 (the signingReport Gradle task prints it).

Step 2. Keep the key out of your code. Open local.properties (it is git-ignored) and add MAPS_API_KEY=your_key_here. Never paste a key into a file you commit or share. At the top of app/build.gradle.kts add the import and loader, and put the placeholder inside defaultConfig:

```kotlin
import java.util.Properties

val localProps = Properties().apply {
    val f = rootProject.file("local.properties")
    if (f.exists()) f.inputStream().use { load(it) }
}

android {
    defaultConfig {
        manifestPlaceholders["MAPS_API_KEY"] = localProps.getProperty("MAPS_API_KEY", "")
    }
}
```

In AndroidManifest.xml add inside <application>:

```kotlin
<meta-data android:name="com.google.android.geo.API_KEY" android:value="${MAPS_API_KEY}" />
```

Step 3. Layout. Create Lab15Activity and use this layout spec.
| Id | View | Notes |
| --- | --- | --- |
| rgType | RadioGroup (horizontal) | rbNormal (checked), rbSatellite, rbTerrain, rbHybrid |
| swTraffic | SwitchCompat | “Traffic” |
| btnCamera | Button | “Tilt camera” |
| btnLocate | Button | “Locate me” |
| tvInfo | TextView | status line |
| map | FragmentContainerView | see XML below, height 0dp, weight 1 |

```kotlin
<androidx.fragment.app.FragmentContainerView
    android:id="@+id/map"
    android:name="com.google.android.gms.maps.SupportMapFragment"
    android:layout_width="match_parent"
    android:layout_height="0dp"
    android:layout_weight="1" />
```

Step 4. Activity code. SupportMapFragment manages the heavy map lifecycle for you.

```kotlin
class Lab15Activity : AppCompatActivity(), OnMapReadyCallback {
    private lateinit var b: ActivityLab15Binding
    private lateinit var map: GoogleMap
    private val client by lazy { LocationServices.getFusedLocationProviderClient(this) }
    private val debreBerhan = LatLng(9.6767, 39.5330)
    private var accuracyCircle: Circle? = null

    private val permLauncher = registerForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { r ->
        if (r.values.any { it }) locateMe()
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab15Binding.inflate(layoutInflater)
        setContentView(b.root)
        (supportFragmentManager.findFragmentById(R.id.map) as SupportMapFragment).getMapAsync(this)

        b.rgType.setOnCheckedChangeListener { _, id ->
            if (::map.isInitialized) map.mapType = when (id) {
                R.id.rbSatellite -> GoogleMap.MAP_TYPE_SATELLITE
                R.id.rbTerrain -> GoogleMap.MAP_TYPE_TERRAIN
                R.id.rbHybrid -> GoogleMap.MAP_TYPE_HYBRID
                else -> GoogleMap.MAP_TYPE_NORMAL
            }
        }
        b.swTraffic.setOnCheckedChangeListener { _, on -> if (::map.isInitialized) map.isTrafficEnabled = on }
        b.btnCamera.setOnClickListener { tilt() }
        b.btnLocate.setOnClickListener { locateMe() }
    }

    override fun onMapReady(googleMap: GoogleMap) {
        map = googleMap
        map.uiSettings.isZoomControlsEnabled = true
        map.uiSettings.isCompassEnabled = true
        map.moveCamera(CameraUpdateFactory.newLatLngZoom(debreBerhan, 14f))

        // Marker with an info window
        map.addMarker(MarkerOptions().position(debreBerhan).title("Debre Berhan").snippet("Tap me: this is the info window"))
        // Overlay: a circle of 1 km
        map.addCircle(CircleOptions().center(debreBerhan).radius(1000.0).strokeColor(Color.BLUE).fillColor(0x220000FF))
        // Geospatial data: a line (path) and a polygon (area)
        map.addPolyline(PolylineOptions().add(LatLng(9.6767, 39.5330), LatLng(9.6800, 39.5380), LatLng(9.6850, 39.5400)).width(10f).color(Color.RED))
        map.addPolygon(PolygonOptions().add(LatLng(9.670, 39.525), LatLng(9.670, 39.535), LatLng(9.664, 39.535), LatLng(9.664, 39.525))
            .strokeColor(Color.MAGENTA).fillColor(0x33FF00FF))

        // A drop-off pin the customer can confirm by dragging it (Lab 13, step 6)
        map.setOnMapLongClickListener { p ->
            map.addMarker(MarkerOptions().position(p).title("Drop-off pin").draggable(true)
                .icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_AZURE)))
            b.tvInfo.text = "Pin at %.5f, %.5f".format(p.latitude, p.longitude)
        }
        map.setOnMarkerDragListener(object : GoogleMap.OnMarkerDragListener {
            override fun onMarkerDragStart(m: Marker) {}
            override fun onMarkerDrag(m: Marker) {}
            override fun onMarkerDragEnd(m: Marker) {
                b.tvInfo.text = "Pin moved to %.5f, %.5f".format(m.position.latitude, m.position.longitude)
            }
        })
    }

    // The camera = target + zoom + bearing + tilt
    private fun tilt() {
        val pos = CameraPosition.Builder().target(debreBerhan).zoom(17f).bearing(90f).tilt(45f).build()
        map.animateCamera(CameraUpdateFactory.newCameraPosition(pos))
    }

    @SuppressLint("MissingPermission")
    private fun locateMe() {
        if (!hasAnyLocation()) {
            permLauncher.launch(arrayOf(Manifest.permission.ACCESS_COARSE_LOCATION, Manifest.permission.ACCESS_FINE_LOCATION))
            return
        }
        map.isMyLocationEnabled = true                                   // the system's blue dot
        client.getCurrentLocation(Priority.PRIORITY_HIGH_ACCURACY, null).addOnSuccessListener { loc ->
            if (loc == null) return@addOnSuccessListener
            val p = LatLng(loc.latitude, loc.longitude)
            accuracyCircle?.remove()
            // The dot is the best guess; the circle is the honest part
            accuracyCircle = map.addCircle(CircleOptions().center(p).radius(loc.accuracy.toDouble())
                .strokeColor(Color.BLUE).fillColor(0x220000FF))
            map.animateCamera(CameraUpdateFactory.newLatLngZoom(p, 16f))
            b.tvInfo.text = "You are here, ±${loc.accuracy} m"
        }
    }
}
```

Step 5. Explore. (1) Switch through all four map types and the traffic layer. (2) Add map.isBuildingsEnabled and map.isIndoorEnabled toggles and test them zoomed in on a city. (3) Press Tilt camera and name the four parts of a camera position. (4) Long-press to drop a pin, drag it, and read the new coordinates. (5) Set the emulator to approximate vs precise permission and compare the accuracy circle in Locate me. (6) Set the emulator location to the swapped point from Lab 13, Step 5, and press Locate me.

Step 6. Choosing a map provider (discussion). Using the lecture's table (Google Maps SDK, MapLibre Native, OpenStreetMap public tiles, devices without Google services), choose a provider for: (a) a university app that must run on phones without Google services, (b) an offline map for a rural health-worker app, (c) a quick coursework demo. Justify each.

Checkpoint: the map shows the marker, circle, line and polygon; Locate me draws the blue dot with an accuracy circle.

Troubleshooting: a grey map means a key problem. Filter Logcat for Google Android Maps SDK and read the authorization message (wrong key, API not enabled, or package/SHA-1 restriction).

Questions

- Why must the key live in local.properties and not in your repository?

- What does SupportMapFragment do for you that a bare view would not?

- Why draw the accuracy circle instead of only the dot?

- Map points, lines and polygons are the three geospatial shapes. Give one real feature for each from your campus.

### Lab 16   Geofencing: “Remind Me When I Arrive”

Time: 90 min · Covers: geofences, GeofencingClient, GeofencingRequest, enter/exit/dwell, PendingIntent and BroadcastReceiver, background location permission, notifications, testing, limits. Best finished on a physical device.

Objectives

- Create a circular geofence around the university and receive transition events.

- Request foreground, background and notification permissions in the correct order.

- Explain why a geofence is better than polling GPS every second.

Step 1. Manifest. Add the extra permissions and the receiver.

```kotlin
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<!-- inside <application> -->
<receiver android:name=".GeofenceReceiver" android:exported="false" />
```

Step 2. Create Lab16Activity. Layout spec: tvStatus, btnFg (“1. Allow location”), btnBg (“2. Allow all the time”), btnNotif (“3. Allow notifications”), etRadius (number, text 100), btnAdd (“Add geofence”), btnRemove (“Remove geofence”), tvLog.

```kotlin
class Lab16Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab16Binding
    private val geofencingClient by lazy { LocationServices.getGeofencingClient(this) }

    // Must be MUTABLE: the system adds the transition data to the intent
    private val pendingIntent: PendingIntent by lazy {
        PendingIntent.getBroadcast(this, 0, Intent(this, GeofenceReceiver::class.java),
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_MUTABLE)
    }

    private val fgLauncher = registerForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { refresh() }
    private val bgLauncher = registerForActivityResult(ActivityResultContracts.RequestPermission()) { refresh() }
    private val notifLauncher = registerForActivityResult(ActivityResultContracts.RequestPermission()) { refresh() }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab16Binding.inflate(layoutInflater)
        setContentView(b.root)
        b.btnFg.setOnClickListener {
            fgLauncher.launch(arrayOf(Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.ACCESS_COARSE_LOCATION))
        }
        b.btnBg.setOnClickListener {                     // background is a SEPARATE request, after foreground
            if (!hasFine()) log("Do step 1 first") else bgLauncher.launch(Manifest.permission.ACCESS_BACKGROUND_LOCATION)
        }
        b.btnNotif.setOnClickListener { notifLauncher.launch(Manifest.permission.POST_NOTIFICATIONS) }
        b.btnAdd.setOnClickListener { addGeofence() }
        b.btnRemove.setOnClickListener {
            geofencingClient.removeGeofences(pendingIntent).addOnSuccessListener { log("Geofence removed") }
        }
    }

    override fun onResume() { super.onResume(); refresh() }

    private fun refresh() {
        b.tvStatus.text = "foreground: ${hasFine()}   background: ${granted(Manifest.permission.ACCESS_BACKGROUND_LOCATION)}" +
            "   notifications: ${granted(Manifest.permission.POST_NOTIFICATIONS)}"
    }

    @SuppressLint("MissingPermission")
    private fun addGeofence() {
        if (!hasFine() || !granted(Manifest.permission.ACCESS_BACKGROUND_LOCATION)) { log("Grant steps 1 and 2 first"); return }
        val radius = b.etRadius.text.toString().toFloatOrNull() ?: 100f
        val fence = Geofence.Builder()
            .setRequestId("university")
            .setCircularRegion(9.6767, 39.5330, radius)
            .setExpirationDuration(Geofence.NEVER_EXPIRE)
            .setTransitionTypes(Geofence.GEOFENCE_TRANSITION_ENTER or Geofence.GEOFENCE_TRANSITION_EXIT or Geofence.GEOFENCE_TRANSITION_DWELL)
            .setLoiteringDelay(30_000)                  // stay 30 s inside to count as DWELL
            .build()
        val request = GeofencingRequest.Builder()
            .setInitialTrigger(GeofencingRequest.INITIAL_TRIGGER_ENTER)
            .addGeofence(fence)
            .build()
        geofencingClient.addGeofences(request, pendingIntent)
            .addOnSuccessListener { log("Geofence added: radius ${radius.toInt()} m") }
            .addOnFailureListener { e ->
                log("Failed: " + GeofenceStatusCodes.getStatusCodeString((e as? ApiException)?.statusCode ?: -1))
            }
    }

    private fun log(m: String) { b.tvLog.append(m + "\n") }
}
```

Step 3. The receiver. Create GeofenceReceiver.kt. The system wakes it; the app does not poll.

```kotlin
class GeofenceReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val event = GeofencingEvent.fromIntent(intent) ?: return
        if (event.hasError()) {
            Log.e("Geofence", GeofenceStatusCodes.getStatusCodeString(event.errorCode)); return
        }
        val what = when (event.geofenceTransition) {
            Geofence.GEOFENCE_TRANSITION_ENTER -> "Entered"
            Geofence.GEOFENCE_TRANSITION_EXIT -> "Left"
            Geofence.GEOFENCE_TRANSITION_DWELL -> "Staying in"
            else -> return
        }
        val names = event.triggeringGeofences?.joinToString { it.requestId } ?: "geofence"
        showNotification(context, "$what $names")
    }

    private fun showNotification(context: Context, text: String) {
        if (Build.VERSION.SDK_INT >= 33 &&
            ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) != PackageManager.PERMISSION_GRANTED) return
        val nm = context.getSystemService(NotificationManager::class.java)
        nm.createNotificationChannel(NotificationChannel("geofence", "Geofence alerts", NotificationManager.IMPORTANCE_DEFAULT))
        val n = NotificationCompat.Builder(context, "geofence")
            .setSmallIcon(android.R.drawable.ic_dialog_map)
            .setContentTitle("Arrival reminder")
            .setContentText("$text. Remember to submit your assignment!")
            .setAutoCancel(true)
            .build()
        nm.notify(text.hashCode(), n)
    }
}
```

Step 4. Grant permissions in order. Press 1, then 2 (on Android 11+ the system opens a settings page: choose Allow all the time), then 3. The status line must show all three as true.

Step 5. Test with the emulator. (a) Extended Controls → Location → set a point about 700 m away, for example 9.6710, 39.5290. (b) Press Add geofence. (c) Set the location to 9.6767, 39.5330. (d) Wait: transitions are delivered by the system and can take from several seconds to a couple of minutes. You should get an Entered notification, and after about 30 seconds inside a Staying in one. (e) Set the location outside again to get Left. Close or swipe away the app between steps (c) and (d) to prove that it works without your app running.

Step 6. Experiments. (1) Change the radius to 30 m and 300 m: what do you observe about reliability? Google recommends a radius of at least about 100 m. (2) Add the geofence while already inside: which initial trigger fires? (3) Remove the dwell transition and its loitering delay. (4) Reboot the emulator and test again: geofences are cleared on reboot, so a real app must register them again after BOOT_COMPLETED.

Checkpoint: you receive Enter and Exit notifications without the app in the foreground and without any requestLocationUpdates() call.

Questions

- The lecture asks: should the app request GPS updates every second just to detect arrival? Answer with battery arguments and name the lever that replaces polling.

- Why must background location be requested after foreground access and why does the system send the user to Settings for it?

- A cross-platform table says Android allows about 100 geofences per app and iOS about 20. What design consequence does that have for an app with 500 stores?

- Why is PendingIntent.FLAG_MUTABLE required here?
