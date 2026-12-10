# Mobile Application Development Lab Manual
**Chapter 6: Data and File Storage**  
by Estifanos Abebaw | Platform: Android (Kotlin)

---

## 0.2 Conventions
All code is Kotlin. Imports are left out: press `Alt+Enter` on a red class name to import it. When Studio offers a choice, pick `android.database.Cursor` and `java.util.Date`.

A layout spec table lists the views to drag into the layout. Use a vertical `LinearLayout` with `16dp` padding as the root, and put long outputs inside a `ScrollView`. Use the ids exactly as written or the code will not compile.

Layout files are named `activity_labNN.xml`, so ViewBinding generates `ActivityLabNNBinding` (for example `activity_lab02.xml` → `ActivityLab02Binding`).

If the first view hides under the status bar (Android 15 and later draw edge-to-edge), add `android:fitsSystemWindows="true"` to the root layout.

## 0.3 Tools you will use

| Tool | Where to find it | Used for |
| :--- | :--- | :--- |
| Device Explorer | View → Tool Windows → Device Explorer | Browse the device's `files`, `shared_prefs` and `databases` folders |
| Database Inspector | View → Tool Windows → App Inspection | Live view of SQLite and Room tables |
| Logcat | View → Tool Windows → Logcat | Debug output (`Log.d`) and error messages |

## Part I   Chapter 6: Data and File Storage

### Project A setup (do once)

**Step A1.** `File → New → New Project → Empty Views Activity`.  
Name: `StorageLabs`. Package: `com.example.storagelabs`. Language: Kotlin. Minimum SDK: API 30. (From API 29 onward scoped storage applies, so you will not need the old `WRITE_EXTERNAL_STORAGE` permission.) Click **Finish**.

**Step A2.** Enable ViewBinding. In `app/build.gradle.kts`, inside the `android { }` block add the following, then click **Sync Now**.
```kotlin
buildFeatures { viewBinding = true }
```

**Step A3**. Replace MainActivity with a simple lab menu. Every time you finish creating a lab activity, add one line to the labs list.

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

**Step A4**. To create a lab: right-click the package → New → Activity → Empty Views Activity. Name it `Lab01Activity` (layout name `activity_lab01`). Studio registers it in the manifest. In every new activity, delete the template's `enableEdgeToEdge()` and `ViewCompat.setOnApplyWindowInsetsListener(...)` lines and use the code given in the lab instead.

### Lab 4   SharedPreferences

*Covers: key-value storage, supported types, custom vs activity-based preferences, `apply()` vs `commit()`, XML file location, storing a login flag.*

### Objectives
- Save and load `String`, `Int`, `Boolean`, `Float` and `Long` values.
- Inspect the XML file `SharedPreferences` creates.
- Keep a user logged in with a flag, and explain why you never store a password this way.

**Step 1.** Create `Lab04Activity` with this layout spec:

| Id | View | Notes |
| :--- | :--- | :--- |
| `etName` | EditText | hint “name” |
| `etFontSize` | EditText | inputType `number`, hint “font size” |
| `rbRating` | RatingBar | `numStars` 5, `stepSize` 0.5 |
| `btnSave`, `btnClear` | Button | Save, Clear |
| `btnLogin` | Button | Log in / Log out (toggle) |
| `tvStatus` | TextView | session status |
| `tvOutput` | TextView | messages |

We suggest that you create the layout file yourself to hone your skill, but if you don't have time you can copy-paste [activity_lab04.xml](https://github.com/Debre-birhan-university/android_utility/blob/main/Lab/lab04/activity_lab04.xml).


**Step 2.** Add the code:
```kotlin
class Lab04Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab04Binding
    private val prefs by lazy { getSharedPreferences("settings", MODE_PRIVATE) }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab04Binding.inflate(layoutInflater)
        setContentView(b.root)

        b.btnSave.setOnClickListener { save() }
        b.btnClear.setOnClickListener {
            prefs.edit { clear() }
            b.tvOutput.text = "Cleared"
        }
        b.btnLogin.setOnClickListener { }
    }

    private fun save() {
        prefs.edit {
            putString("name", b.etName.text.toString())
            putInt("fontSize", b.etFontSize.text.toString().toIntOrNull() ?: 16)
            putFloat("rating", b.rbRating.rating)
            putLong("lastSaved", System.currentTimeMillis())
        }
        b.tvOutput.text = "Saved"
    }
}
```

**Step 3.** Make sure to update  `MainActivity`:
```kotlin
private val labs = listOf<Pair<String, Class<*>>>(
    "Lab 4 – SharedPreferences" to Lab04Activity::class.java
)
```
Run the app, fill all fields, press **Save**, then force-stop the app (Stop button) and relaunch.

**Step 4.** Inspect the XML. In Device Explorer open `/data/data/com.example.storagelabs/shared_prefs/settings.xml`. Identify each key, its XML tag (`string`, `int`, `float`, `long` — and `boolean` once you implement `btnLogin`) and its value.

Even though you can clearly see the file we filled has been saved in local storage, every time we launch the app the fields are empty. To read values from preference storage and populate the UI every time the activity starts, add a `load()` function in `Lab04Activity.kt` and call it from `onCreate()`:
```kotlin
private fun load() {
    // loading from shared preference
    val name = prefs.getString("name", "")
    val fontSize = prefs.getInt("fontSize", 16)
    val rating = prefs.getFloat("rating", 0f)
    val time = prefs.getLong("lastSaved", 0L)

    // setting values up
    b.etName.setText(name)
    b.etFontSize.setText(fontSize.toString())
    b.rbRating.rating = rating
    b.tvOutput.text = if (time == 0L) "Nothing saved yet" else "Last saved: ${Date(time)}"
}
```
Notice that after you click the **Clear** button, though the values have been cleared, the UI still shows the old values—so either reset each UI field to its default or call `load()` to update the UI.

**Step 5.** Activity-based preferences. Add this line inside `save()`:
```kotlin
getPreferences(MODE_PRIVATE).edit { putString("lastScreen", "Lab04") } // activity-based
```
Save again and look in `shared_prefs/`. A second file named after the activity class (`Lab04Activity.xml`) now exists. This is the difference between `getPreferences()` and `getSharedPreferences(name)`.

> [!IMPORTANT]
> Now that you know how to save and load to and from SharedPreferences, implement the remaining login button functionality: keep a user logged in with a `Boolean` flag, update `tvStatus` and `btnLogin`, and explain why you never store a password this way.


### Lab 1   Data Lifecycles and Choosing the Right Storage

*Covers: persistence; UI, session and persistent state; data storage vs file storage; the storage types available on Android.*

### Objectives
- Show experimentally the difference between UI state, session state and persistent state.
- Choose a suitable storage type for a given piece of data using size, structure, access pattern and sharing.

> [!WARNING]
> First create `Lab01Activity` following the steps in [activity creation](https://github.com/Debre-birhan-university/android_utility/blob/main/docs/LAB_MANUAL.md#creating_activity).

**Step 1.** Create `Lab01Activity` with this layout spec:

| Id | View | Text |
| :--- | :--- | :--- |
| `tvUi` | TextView | UI state |
| `tvSession` | TextView | Session state |
| `tvPersistent` | TextView | Persistent state |
| `btnPlus` | Button | +1 |

If you want my implementation, see [activity_lab01.xml](https://github.com/Debre-birhan-university/android_utility/blob/main/Lab/lab01/activity_01lab.xml) (make sure to name your local layout file `activity_lab01.xml` so `ActivityLab01Binding` is generated).

**Step 2.** Three counters, three lifetimes. Type this code inside of `Lab01Activity.kt`:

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

**Step 3.** Make sure to update  `MainActivity`, run the app, and perform each action in the table. Write down what you observe, then compare with the expected columns.
```kotlin
private val labs = listOf<Pair<String, Class<*>>>(
        "Lab 4 – SharedPreferences" to Lab04Activity::class.java,
        "Lab 1 - UI State" to Lab01Activity::class.java
    )
```
| Action | UI | Session | Persistent |
| --- | --- | --- | --- |
| Tap +1 five times | 5 | 5 | 5 |
| Rotate the emulator (rotate buttons on the toolbar) | 0 | 5 | 5 |
| Stop the app with the red Stop button in Android Studio, then relaunch | 0 | 0 | 5 |
| `Settings → Apps → StorageLabs → Storage → Clear storage`, relaunch | 0 | 0 | 0 |

**Step 4**. Classification exercise. For each item decide (a) which lifecycle it belongs to and (b) the best storage: preferences/DataStore, database, internal file, shared media, Storage Access Framework (SAF), or cloud. Justify using size, structure, access frequency and sharing.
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

## Lab 2: File Storage: Internal
*Covers: File API, `filesDir`, `openFileOutput`*

### Objectives
- Write, read, and delete files in internal storage.

> [!WARNING]
> First create `Lab02Activity` following the steps in [activity creation](https://github.com/Debre-birhan-university/android_utility/blob/main/docs/LAB_MANUAL.md#creating_activity).

**Step 1.** Create `Lab02Activity` with this layout spec:

| Id | View | Hint / Text |
| :--- | :--- | :--- |
| `etFilename` | EditText | file name (for example `note.txt`) |
| `etContent` | EditText | content (multi-line) |
| `btnSaveInt` | Button | Save |
| `btnReadInt` | Button | Read |
| `btnDelete` | Button | Delete |
| `tvOutput` | TextView | inside a ScrollView |

For reference, here is my implementation of the layout file: [activity_lab02.xml](https://github.com/Debre-birhan-university/android_utility/blob/main/Lab/lab02/activity_lab02.xml).

**Step 2.** Add the activity code and register it in `MainActivity`.
```kotlin
class Lab02Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab02Binding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        b = ActivityLab02Binding.inflate(layoutInflater)
        setContentView(b.root)

        b.btnSaveInt.setOnClickListener {
            saveInternal(b.etFilename.text.toString().trim(), b.etContent.text.toString())
        }
        b.btnReadInt.setOnClickListener {
            readInternal(b.etFilename.text.toString().trim())
        }
        b.btnDelete.setOnClickListener {
            deleteInternal(b.etFilename.text.toString().trim())
        }
    }

    /**
     * Save text content to internal storage.
     * @param name the name of the file
     * @param text the content to save
     */
    private fun saveInternal(name: String, text: String) {
        if (name.isBlank()) {
            b.tvOutput.text = "Please enter a file name"
            return
        }
        openFileOutput(name, MODE_PRIVATE).use { handler ->
            handler.write(text.toByteArray())
        }
        b.tvOutput.text = "Saved to ${File(filesDir, name).absolutePath}"
    }

    /**
     * Read text content from internal storage and display it in tvOutput.
     * @param name the name of the file
     */
    private fun readInternal(name: String) {
        if (name.isBlank()) {
            b.tvOutput.text = "Please enter a file name"
            return
        }
        val file = File(filesDir, name) // File API
        val content = if (file.exists()) file.readText() else "No such file: $name"
        b.tvOutput.text = content
    }

    private fun deleteInternal(name: String) {
        if (name.isBlank()) {
            b.tvOutput.text = "Please enter a file name"
            return
        }
        if (File(filesDir, name).delete()) {
            b.tvOutput.text = "Deleted $name"
        } else {
            b.tvOutput.text = "Nothing deleted"
        }
    }
}
```

**Step 3.** Make sure to update  `MainActivity` and Run the lab. Save `hello.txt` internally with the content `Hello world!`, then read 
```kotlin
private val labs = listOf<Pair<String, Class<*>>>(
    "Lab 4 – SharedPreferences" to Lab04Activity::class.java,
    "Lab 1 - UI State" to Lab01Activity::class.java,
    "Lab 2 - File Storage" to Lab02Activity::class.java,
)
```

**Step 4.** Find the files. Open Device Explorer and navigate to:  
`/data/data/com.example.storagelabs/files/` (internal)
## Lab 3   Shared Storage: MediaStore, Photo Picker, SAF and All-Files Access

*Covers: shared media, shared documents, Storage Access Framework, `MANAGE_EXTERNAL_STORAGE`, `Environment.isExternalStorageManager()`, the storage-type permission table.*

### Objectives
- Save an image to shared storage with MediaStore and see it in the Gallery.
- Pick media with the system Photo Picker and read/write documents with SAF, with no permissions.
- Understand when all-files access is requested and why Google Play restricts it.

**Step 1.** Create `Lab03Activity` with this layout spec:
> [!WARNING]
> First create `Lab03Activity` following the steps in [activity creation](https://github.com/Debre-birhan-university/android_utility/blob/main/docs/LAB_MANUAL.md#creating_activity).

| Id | View | Text |
| :--- | :--- | :--- |
| `btnSaveImage` | Button | Save image to Pictures (MediaStore) |
| `btnPick` | Button | Pick image (Photo Picker) |
| `imgPreview` | ImageView | height 200dp |
| `btnCreateDoc` | Button | Create document (SAF) |
| `btnOpenDoc` | Button | Open document (SAF) |
| `btnAllFiles` | Button | Check all-files access |
| `tvOutput` | TextView | |

For reference, here is my implementation of the layout file: [activity_lab03.xml](https://github.com/Debre-birhan-university/android_utility/blob/main/Lab/lab03/activity_lab03.xml).

**Step 2.** Add the code:
```kotlin
class Lab03Activity : AppCompatActivity() {
    private lateinit var b: ActivityLab03Binding

    // Photo Picker: no permission needed
    private val pickMedia = registerForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
        if (uri != null) {
            b.imgPreview.setImageURI(uri)
            say("Picked: $uri")
        } else {
            say("Nothing selected")
        }
    }

    // SAF: the user chooses the location through the system file picker
    private val createDoc = registerForActivityResult(ActivityResultContracts.CreateDocument("text/plain")) { uri ->
        if (uri != null) {
            contentResolver.openOutputStream(uri)?.use {
                it.write("Written through the Storage Access Framework".toByteArray())
            }
            say("Created: $uri")
        }
    }

    private val openDoc = registerForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
        if (uri != null) {
            val text = contentResolver.openInputStream(uri)?.bufferedReader()?.use { it.readText() }
            say("Read from $uri\n\n$text")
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

    private fun say(msg: String) {
        b.tvOutput.text = msg
    }

    private fun saveImageToPictures() {
        val bmp = Bitmap.createBitmap(400, 400, Bitmap.Config.ARGB_8888).apply {
            eraseColor(Color.rgb((0..255).random(), (0..255).random(), (0..255).random()))
        }
        val values = ContentValues().apply {
            put(MediaStore.Images.Media.DISPLAY_NAME, "lab3_${System.currentTimeMillis()}.png")
            put(MediaStore.Images.Media.MIME_TYPE, "image/png")
            put(MediaStore.Images.Media.RELATIVE_PATH, Environment.DIRECTORY_PICTURES + "/StorageLabs")
        }
        val uri = contentResolver.insert(MediaStore.Images.Media.EXTERNAL_CONTENT_URI, values)
        if (uri == null) {
            say("Insert failed")
            return
        }
        contentResolver.openOutputStream(uri)?.use {
            bmp.compress(Bitmap.CompressFormat.PNG, 100, it)
        }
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

**Step 3.** For the all-files demo add this line to `AndroidManifest.xml` (above `<application>`). It is a demonstration only; do not ship it in a normal app.
```xml
<uses-permission
    android:name="android.permission.MANAGE_EXTERNAL_STORAGE"
    tools:ignore="ScopedStorage" />
```

**Step 4.** Make sure to update  `MainActivity` and  Run and test in this order:
```kotlin
private val labs = listOf<Pair<String, Class<*>>>(
    "Lab 4 – SharedPreferences" to Lab04Activity::class.java,
    "Lab 1 - UI State" to Lab01Activity::class.java,
    "Lab 2 - File Storage" to Lab02Activity::class.java,
     "Lab 3 - Media & Documents" to Lab03Activity::class.java
)
```

1. Save image three times, then open the emulator's Photos or Files app and look in `Pictures/StorageLabs`.
2. Pick image: the system picker opens; select one of your images and confirm it shows in the preview.
3. Create document, choose Documents, save. Then Open document and select it.
4. Check all-files access: the system page opens; switch the toggle for your app on, return and tap again to see “granted”.
5. Uninstall the app and check whether `Pictures/StorageLabs` still contains the images.

**Checkpoint:** You completed steps 1–4 without ever showing a runtime permission dialog; the images from step 4.5 remain after uninstall.

### Questions
1. Using the lecture's permission table: which storage permission, if any, was needed for each action in Step 4?
2. Why do saved images survive uninstall here but `hello.txt` from Lab 2 did not?
3. A notes app wants to export a PDF the user chooses where to keep. MediaStore, SAF, or all-files access? Explain.
4. Why does Google Play treat `MANAGE_EXTERNAL_STORAGE` as a sensitive permission?


## Lab 6   SQLite: DBHelper, Database Adapter and CRUD

*Covers: SQLite, `SQLiteOpenHelper`, version management, the database-adapter pattern, `writableDatabase`, `ContentValues`, `readableDatabase`, `Cursor`, internal and permission-free storage.*

### Objectives
- Build a `DBHelper` (creation and versioning) and a database adapter (CRUD) as in the lecture.
- Insert, update, delete, list and search rows, and read results through a `Cursor`.
- Upgrade a database schema without losing data.

**Step 1.** . Create `DBHelper.kt`. It only creates the database and manages versions (NOTE: these is not activity file ).
```kotlin
class DBHelper(context: Context) : SQLiteOpenHelper(context, DB_NAME, null, DB_VERSION) {
    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL(
            """
            CREATE TABLE $TABLE (
                $COL_ID INTEGER PRIMARY KEY AUTOINCREMENT,
                $COL_NAME TEXT NOT NULL,
                $COL_DEPT TEXT,
                $COL_AGE INTEGER,
                $COL_GPA REAL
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

**Step 2.** Database adapter. Create `StudentDbAdapter.kt`. It owns all CRUD, so activities never write SQL. (In the slides `getWriteableDatabase()` is written this way; in the real API and in Kotlin it is `getWritableDatabase()` / the property `writableDatabase`.)
```kotlin
data class Student(val id: Long, val name: String, val dept: String, val age: Int, val gpa: Double)

class StudentDbAdapter(context: Context) {
    private val helper = DBHelper(context)
    private val byId = "${DBHelper.COL_ID} = ?"

    private fun values(name: String, dept: String, age: Int, gpa: Double) = ContentValues().apply {
        put(DBHelper.COL_NAME, name) // ContentValues = column -> value pairs
        put(DBHelper.COL_DEPT, dept)
        put(DBHelper.COL_AGE, age)
        put(DBHelper.COL_GPA, gpa)
    }

    // ---- write methods use getWritableDatabase() ----
    fun insert(name: String, dept: String, age: Int, gpa: Double): Long =
        helper.writableDatabase.insert(DBHelper.TABLE, null, values(name, dept, age, gpa)) // -1 on failure

    fun update(id: Long, name: String, dept: String, age: Int, gpa: Double): Int =
        helper.writableDatabase.update(DBHelper.TABLE, values(name, dept, age, gpa), byId, arrayOf(id.toString()))

    fun delete(id: Long): Int =
        helper.writableDatabase.delete(DBHelper.TABLE, byId, arrayOf(id.toString()))

    // ---- read methods use getReadableDatabase() and return a Cursor ----
    fun getAll(): Cursor =
        helper.readableDatabase.query(DBHelper.TABLE, null, null, null, null, null, "${DBHelper.COL_NAME} ASC")

    fun search(text: String): Cursor =
        helper.readableDatabase.query(
            DBHelper.TABLE,
            null,
            "${DBHelper.COL_NAME} LIKE ?",
            arrayOf("%$text%"),
            null,
            null,
            "${DBHelper.COL_NAME} ASC"
        )

    fun count(): Long = DatabaseUtils.queryNumEntries(helper.readableDatabase, DBHelper.TABLE)

    fun close() = helper.close()
}
```

**Step 3.** Create `Lab06Activity` with this layout spec (the `ListView` uses height `0dp` and weight `1`).

| Id | View | Notes |
| :--- | :--- | :--- |
| `etName`, `etDept` | EditText | hints “name”, “department” |
| `etAge` | EditText | inputType `number` |
| `etGpa` | EditText | inputType `numberDecimal` |
| `btnAdd`, `btnUpdate`, `btnDelete` | Button | Add, Update, Delete |
| `etSearch`, `btnSearch` | EditText, Button | search by name |
| `tvCount` | TextView | row count |
| `lvStudents` | ListView | the list |

For your reference, here is my implementation: [activity_lab06.xml](https://github.com/Debre-birhan-university/android_utility/blob/main/Lab/lab06/activity_lab06.xml).

**Step 4.** Activity code. Notice the loop that turns a `Cursor` into objects and that the cursor is always closed (`use`). Register this activity in `MainActivity` before running.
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
            b.etName.setText(s.name)
            b.etDept.setText(s.dept)
            b.etAge.setText(s.age.toString())
            b.etGpa.setText(s.gpa.toString())
        }
        refresh()
    }

    override fun onDestroy() {
        db.close()
        super.onDestroy()
    }

    private fun age() = b.etAge.text.toString().toIntOrNull() ?: 0
    private fun gpa() = b.etGpa.text.toString().toDoubleOrNull() ?: 0.0
    private fun toast(m: String) = Toast.makeText(this, m, Toast.LENGTH_SHORT).show()

    private fun add() {
        val name = b.etName.text.toString().trim()
        if (name.isEmpty()) return toast("Name is required")
        val id = db.insert(name, b.etDept.text.toString(), age(), gpa())
        toast(if (id == -1L) "Insert failed" else "Inserted row $id")
        clearForm()
        refresh()
    }

    private fun update() {
        val id = selectedId ?: return toast("Tap a row first")
        val rows = db.update(id, b.etName.text.toString(), b.etDept.text.toString(), age(), gpa())
        toast("$rows row(s) updated")
        clearForm()
        refresh()
    }

    private fun delete() {
        val id = selectedId ?: return toast("Tap a row first")
        toast("${db.delete(id)} row(s) deleted")
        clearForm()
        refresh()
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
        b.lvStudents.adapter = ArrayAdapter(
            this,
            android.R.layout.simple_list_item_1,
            list.map { "${it.id}. ${it.name} | ${it.dept} | age ${it.age} | GPA ${it.gpa}" }
        )
        b.tvCount.text = "Rows: ${list.size}"
    }
}
```

**Step 5.** make sure to add these activity to `mainActivity` menue list and follow these Test plan. Perform each row and tick it off.

| # | Action | Expected |
| :-: | :--- | :--- |
| 1 | Add five students with different departments and GPAs | List shows five rows, sorted by name |
| 2 | Tap a row, change the GPA, press Update | “1 row(s) updated”, list refreshes |
| 3 | Tap a row, press Delete | Row disappears, count drops |
| 4 | Search for a letter that appears in some names | Only matching rows listed |
| 5 | Add a row with an empty name | “Name is required”, nothing inserted |
| 6 | Stop the app and relaunch | All data is still there |

**Step 6.** Inspect the database. Two ways:
- (a) `App Inspection → Database Inspector`: select your running process, open `school.db`, browse `students`, and run `SELECT * FROM students WHERE gpa > 3` live.
- (b) `Device Explorer`: `/data/data/com.example.storagelabs/databases/school.db`.

**Step 7.** Schema upgrade. Real apps change. Add an `email` column without deleting users' data. First update `onCreate` (so new installs have the column), then bump the version and add the upgrade branch:
```kotlin
// in onCreate's CREATE TABLE add: email TEXT
const val DB_VERSION = 2

override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
    if (oldVersion < 2) db.execSQL("ALTER TABLE $TABLE ADD COLUMN email TEXT")
}
```
Run it over the existing install (do not uninstall). Confirm in Database Inspector that the old rows are intact and the new column exists.

**Checkpoint:** All six test-plan rows pass and the upgrade keeps your data.
