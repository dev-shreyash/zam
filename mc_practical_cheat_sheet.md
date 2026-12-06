# Mobile Computing Practical Exam: Complete Master Cheat Sheet


## Phase 0: The Failsafe Environment Setup
**Do this before looking at the question paper.**
1. **Create Exam Folder:** On Desktop, create folder **`MCA_III_Nov_2024_MCL`** and inside it create a folder with your **Seat No** (e.g., **`C25012`**).
2. **Launch Android Studio:** Open **Android Studio** -> Click **Device Manager** (right sidebar) -> Click **Play (▶)** next to **Medium Phone API 36.0** (or available AVD) so the emulator boots in the background.
3. **Android Project Setup (For Java Questions):** **File** -> **New** -> **New Project** -> **Empty Views Activity** -> Language: **Java** -> Minimum SDK: **API 24** -> **Finish**.
4. **Flutter Project Setup (For Flutter Questions):** **File** -> **New** -> **New Flutter Project** -> Select **Flutter** (verify Flutter SDK path) -> Name: `flutter_exam` -> **Create**.
5. **Enable Internet Permission (Failsafe for Volley / Retrofit / OkHttp / Location):** Open **`app/manifests/AndroidManifest.xml`** and add above `<application>`:
   ```xml
   <uses-permission android:name="android.permission.INTERNET" />
   ```


---


## 1. Android UI Controls, Layouts, CheckBoxes, AlertDialog & SeekBar
* **App to Open:** Android Studio.
* **How to Launch/Start:** **File** -> **New** -> **New Project** -> **Empty Views Activity** -> Language: **Java**.
* **Failsafe/Troubleshooting:** If `R.id` shows red errors, click **Build** -> **Clean Project**, then **File** -> **Sync Project with Gradle Files**. If app crashes on button click, ensure `setContentView(R.layout.activity_main);` is called before `findViewById`.


### Execution: 5 CheckBoxes (Semester Courses) + Gender RadioButtons + AlertDialog (PYQ Paper 3 Q1.B & Manual 1.9)
**`res/layout/activity_main.xml`**
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Select Semester Courses:"
        android:textSize="18sp" />

    <CheckBox android:id="@+id/cb1" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Mobile Computing" />
    <CheckBox android:id="@+id/cb2" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Big Data Analytics" />
    <CheckBox android:id="@+id/cb3" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Software Testing (STQA)" />
    <CheckBox android:id="@+id/cb4" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Cyber Security (CSDF)" />
    <CheckBox android:id="@+id/cb5" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="MIS" />

    <RadioGroup
        android:id="@+id/rgGender"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal">
        <RadioButton android:id="@+id/rbMale" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Male" />
        <RadioButton android:id="@+id/rbFemale" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Female" />
    </RadioGroup>
</LinearLayout>
```

**`MainActivity.java`**
```java
package com.example.myapplication;

import android.os.Bundle;
import android.widget.CheckBox;
import android.widget.RadioButton;
import android.widget.RadioGroup;
import androidx.appcompat.app.AlertDialog;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {
    CheckBox cb1, cb2, cb3, cb4, cb5;
    RadioGroup rgGender;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        cb1 = findViewById(R.id.cb1);
        cb2 = findViewById(R.id.cb2);
        cb3 = findViewById(R.id.cb3);
        cb4 = findViewById(R.id.cb4);
        cb5 = findViewById(R.id.cb5);
        rgGender = findViewById(R.id.rgGender);

        // Trigger AlertDialog when any course CheckBox is clicked (PYQ Paper 3 Q1.B)
        cb1.setOnClickListener(v -> showCourseAlert(cb1));
        cb2.setOnClickListener(v -> showCourseAlert(cb2));
        cb3.setOnClickListener(v -> showCourseAlert(cb3));
        cb4.setOnClickListener(v -> showCourseAlert(cb4));
        cb5.setOnClickListener(v -> showCourseAlert(cb5));

        // Trigger AlertDialog when Gender RadioButton is selected
        rgGender.setOnCheckedChangeListener((group, checkedId) -> {
            RadioButton rb = findViewById(checkedId);
            if (rb != null) showAlert("Gender Selected", "Selected: " + rb.getText());
        });
    }

    private void showCourseAlert(CheckBox cb) {
        if (cb.isChecked()) {
            showAlert("Selected Course", "Course: " + cb.getText().toString());
        }
    }

    private void showAlert(String title, String msg) {
        new AlertDialog.Builder(this)
                .setTitle(title)
                .setMessage(msg)
                .setPositiveButton("OK", null)
                .show(); // Display AlertDialog
    }
}
```


### Execution: Change Image Brightness OR Font Size using SeekBar (PYQ Paper 6 Q1.A & Manual 1.13)
* **Setup Image:** Copy any `.png`/`.jpg` (or use `@mipmap/ic_launcher`) into **`res/drawable/sample.png`**.

**`res/layout/activity_main.xml`**
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="20dp">

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="220dp"
        android:layout_height="220dp"
        android:src="@mipmap/ic_launcher" />

    <TextView
        android:id="@+id/tvSample"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Brightness / Font Size Demo"
        android:textSize="20sp"
        android:layout_marginTop="20dp" />

    <SeekBar
        android:id="@+id/seekBar"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:max="255"
        android:progress="128"
        android:layout_marginTop="20dp" />
</LinearLayout>
```

**`MainActivity.java`**
```java
package com.example.myapplication;

import android.graphics.PorterDuff;
import android.graphics.Color;
import android.os.Bundle;
import android.widget.ImageView;
import android.widget.SeekBar;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {
    ImageView imageView;
    TextView tvSample;
    SeekBar seekBar;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        imageView = findViewById(R.id.imageView);
        tvSample = findViewById(R.id.tvSample);
        seekBar = findViewById(R.id.seekBar);

        seekBar.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
            @Override
            public void onProgressChanged(SeekBar seekBar, int progress, boolean fromUser) {
                // 1. Change Image Brightness/Opacity (PYQ Paper 6 Q1.A)
                imageView.setImageAlpha(progress); // 0 (dark/transparent) to 255 (full brightness)

                // 2. Change Font Size (Manual 1.13)
                tvSample.setTextSize(Math.max(12, progress / 4));
            }
            @Override public void onStartTrackingTouch(SeekBar seekBar) {}
            @Override public void onStopTrackingTouch(SeekBar seekBar) {}
        });
    }
}
```


### Execution: Activity Lifecycle, Calculator (Divide-by-Zero Alert), ListView, ProgressBar & Fragments (Manual 1.1, 1.8, 1.10, 1.11, 1.14)
```java
// 1. Activity Lifecycle (Manual 1.1) - Override inside MainActivity:
@Override protected void onStart() { super.onStart(); Toast.makeText(this, "onStart", Toast.LENGTH_SHORT).show(); }
@Override protected void onResume() { super.onResume(); Toast.makeText(this, "onResume", Toast.LENGTH_SHORT).show(); }
@Override protected void onPause() { super.onPause(); Toast.makeText(this, "onPause", Toast.LENGTH_SHORT).show(); }
@Override protected void onStop() { super.onStop(); Toast.makeText(this, "onStop", Toast.LENGTH_SHORT).show(); }
@Override protected void onDestroy() { super.onDestroy(); Toast.makeText(this, "onDestroy", Toast.LENGTH_SHORT).show(); }

// 2. Calculator Divide-by-Zero Alert Validation (Manual 1.10):
if (b == 0) {
    new AlertDialog.Builder(this).setTitle("Error").setMessage("Division by zero not allowed!").setPositiveButton("OK", null).show();
    return;
}

// 3. ListView with ArrayAdapter (Manual 1.11):
String[] subjects = {"Mobile Computing", "Big Data", "STQA", "CSDF", "MIS"};
ArrayAdapter<String> adapter = new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, subjects);
listView.setAdapter(adapter);

// 4. Switch Fragments on Button Click (Manual 1.8 - Requires FrameLayout R.id.frameLayout):
getSupportFragmentManager().beginTransaction().replace(R.id.frameLayout, new FirstFragment()).commit();
```


---


## 2. Intents (Explicit & Implicit) & Registration Forms
* **App to Open:** Android Studio.
* **How to Launch/Start:** Create Second Activity via Right-click **`app/java/com.example.myapplication`** -> **New** -> **Activity** -> **Empty Views Activity** -> Name: **`MainActivity2`** -> **Finish**.
* **Failsafe/Troubleshooting:** If `startActivity(intent)` crashes with `ActivityNotFoundException`, verify `<activity android:name=".MainActivity2" />` exists inside **`AndroidManifest.xml`**.


### Execution: Student Registration Form (RelativeLayout) / Login Form + Explicit Intent & Bundle + Implicit Intent (PYQ Paper 4 Q1.B, Paper 7 Q1.B, Paper 8 Q1.A)
**`res/layout/activity_main.xml`**
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvHeader"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Student Registration / Login"
        android:textSize="22sp"
        android:textStyle="bold"
        android:layout_centerHorizontal="true" />

    <EditText
        android:id="@+id/etName"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Name / Username"
        android:layout_below="@id/tvHeader"
        android:layout_marginTop="16dp" />

    <EditText
        android:id="@+id/etRollNo"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Roll No / Password"
        android:layout_below="@id/etName"
        android:layout_marginTop="16dp" />

    <EditText
        android:id="@+id/etCourse"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Course / URL / Phone"
        android:layout_below="@id/etRollNo"
        android:layout_marginTop="16dp" />

    <Button
        android:id="@+id/btnSubmit"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Submit (Explicit Intent)"
        android:layout_below="@id/etCourse"
        android:layout_centerHorizontal="true"
        android:layout_marginTop="20dp" />

    <Button
        android:id="@+id/btnImplicitWeb"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Open Browser (Implicit Intent)"
        android:layout_below="@id/btnSubmit"
        android:layout_centerHorizontal="true"
        android:layout_marginTop="10dp" />
</RelativeLayout>
```

**`MainActivity.java`**
```java
package com.example.myapplication;

import android.content.Intent;
import android.net.Uri;
import android.os.Bundle;
import android.provider.MediaStore;
import android.widget.Button;
import android.widget.EditText;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {
    EditText etName, etRollNo, etCourse;
    Button btnSubmit, btnImplicitWeb;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etName = findViewById(R.id.etName);
        etRollNo = findViewById(R.id.etRollNo);
        etCourse = findViewById(R.id.etCourse);
        btnSubmit = findViewById(R.id.btnSubmit);
        btnImplicitWeb = findViewById(R.id.btnImplicitWeb);

        // Explicit Intent with Bundle (PYQ Paper 4 Q1.B, Paper 7 Q1.B, Paper 8 Q1.A)
        btnSubmit.setOnClickListener(v -> {
            Intent intent = new Intent(MainActivity.this, MainActivity2.class);
            Bundle bundle = new Bundle();
            bundle.putString("name", etName.getText().toString());
            bundle.putString("rollNo", etRollNo.getText().toString());
            bundle.putString("course", etCourse.getText().toString());
            intent.putExtras(bundle); // Attach bundle to explicit intent
            startActivity(intent);
        });

        // Implicit Intent (PYQ Paper 8 Q1.A & Manual 1.7)
        btnImplicitWeb.setOnClickListener(v -> {
            Intent webIntent = new Intent(Intent.ACTION_VIEW, Uri.parse("https://www.google.com"));
            startActivity(webIntent);

            // Other Implicit Intents if asked:
            // Dialer: new Intent(Intent.ACTION_VIEW, Uri.parse("tel:9876543210"));
            // Camera: new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
            // Gallery: new Intent(Intent.ACTION_VIEW, Uri.parse("content://media/external/images/media/"));
            // Contacts: new Intent(Intent.ACTION_VIEW, Uri.parse("content://contacts/people/"));
        });
    }
}
```

**`res/layout/activity_main2.xml`**
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="20dp">

    <TextView
        android:id="@+id/tvResult"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="22sp"
        android:textStyle="bold" />
</LinearLayout>
```

**`MainActivity2.java`**
```java
package com.example.myapplication;

import android.os.Bundle;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity2 extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main2);

        TextView tvResult = findViewById(R.id.tvResult);
        Bundle bundle = getIntent().getExtras(); // Retrieve Bundle
        if (bundle != null) {
            String name = bundle.getString("name");
            String roll = bundle.getString("rollNo");
            String course = bundle.getString("course");
            tvResult.setText("Welcome, " + name + "!\nRoll No: " + roll + "\nCourse: " + course);
        }
    }
}
```


---


## 3. Data Persistence: SharedPreferences, Internal & External Storage
* **App to Open:** Android Studio.
* **How to Launch/Start:** Edit **`activity_main.xml`** and **`MainActivity.java`**.
* **Failsafe/Troubleshooting:** To inspect saved files in the emulator, click **View** -> **Tool Windows** -> **Device Explorer** and navigate to **`/data/data/com.example.myapplication/files/`** (Internal) or **`shared_prefs/`** (SharedPreferences).


### Execution: Login Form with "Remember Me" CheckBox using SharedPreferences (PYQ Paper 9 Q1.B & Paper 10 Q1.A)
**`res/layout/activity_main.xml`**
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="20dp">

    <EditText android:id="@+id/etUser" android:layout_width="match_parent" android:layout_height="wrap_content" android:hint="Username" />
    <EditText android:id="@+id/etPass" android:layout_width="match_parent" android:layout_height="wrap_content" android:hint="Password" android:inputType="textPassword" />
    <CheckBox android:id="@+id/chkRemember" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Remember Me" />
    <Button android:id="@+id/btnLogin" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Login / Save" />
    <TextView android:id="@+id/tvSaved" android:layout_width="wrap_content" android:layout_height="wrap_content" android:textSize="18sp" android:layout_marginTop="16dp" />
</LinearLayout>
```

**`MainActivity.java`**
```java
package com.example.myapplication;

import android.content.SharedPreferences;
import android.os.Bundle;
import android.widget.*;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {
    EditText etUser, etPass;
    CheckBox chkRemember;
    Button btnLogin;
    TextView tvSaved;
    SharedPreferences prefs;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etUser = findViewById(R.id.etUser);
        etPass = findViewById(R.id.etPass);
        chkRemember = findViewById(R.id.chkRemember);
        btnLogin = findViewById(R.id.btnLogin);
        tvSaved = findViewById(R.id.tvSaved);

        prefs = getSharedPreferences("LoginPrefs", MODE_PRIVATE);

        // Auto-load saved credentials if "Remember Me" was checked
        if (prefs.getBoolean("remember", false)) {
            etUser.setText(prefs.getString("username", ""));
            etPass.setText(prefs.getString("password", ""));
            chkRemember.setChecked(true);
            tvSaved.setText("Loaded User: " + prefs.getString("username", ""));
        }

        btnLogin.setOnClickListener(v -> {
            String u = etUser.getText().toString();
            String p = etPass.getText().toString();
            SharedPreferences.Editor editor = prefs.edit();

            if (chkRemember.isChecked()) {
                editor.putString("username", u); // Save username
                editor.putString("password", p); // Save password
                editor.putBoolean("remember", true);
                editor.apply();
                Toast.makeText(this, "Saved in SharedPreferences!", Toast.LENGTH_SHORT).show();
            } else {
                editor.clear().apply(); // Clear if unchecked
            }
            tvSaved.setText("Welcome, " + u + "!");
        });
    }
}
```


### Execution: Read & Write Internal Storage (PYQ Paper 5 Q1.B & Manual 2.1)
**`res/layout/activity_main.xml`**
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp">

    <EditText android:id="@+id/etInput" android:layout_width="match_parent" android:layout_height="wrap_content" android:hint="Enter text to save" />
    <Button android:id="@+id/btnSave" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Save to Internal Storage" />
    <Button android:id="@+id/btnRead" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Read from Internal Storage" />
    <TextView android:id="@+id/tvOutput" android:layout_width="match_parent" android:layout_height="wrap_content" android:textSize="18sp" android:layout_marginTop="16dp" />
</LinearLayout>
```

**`MainActivity.java`**
```java
package com.example.myapplication;

import android.os.Bundle;
import android.widget.*;
import androidx.appcompat.app.AppCompatActivity;
import java.io.*;

public class MainActivity extends AppCompatActivity {
    EditText etInput;
    TextView tvOutput;
    String fileName = "myInternalFile.txt";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etInput = findViewById(R.id.etInput);
        tvOutput = findViewById(R.id.tvOutput);
        Button btnSave = findViewById(R.id.btnSave);
        Button btnRead = findViewById(R.id.btnRead);

        // Write to Internal Storage
        btnSave.setOnClickListener(v -> {
            try (FileOutputStream fos = openFileOutput(fileName, MODE_PRIVATE)) {
                fos.write(etInput.getText().toString().getBytes());
                etInput.setText("");
                Toast.makeText(this, "Saved to Internal Storage!", Toast.LENGTH_SHORT).show();
            } catch (IOException e) { e.printStackTrace(); }
        });

        // Read from Internal Storage
        btnRead.setOnClickListener(v -> {
            try (FileInputStream fis = openFileInput(fileName);
                 BufferedReader br = new BufferedReader(new InputStreamReader(fis))) {
                StringBuilder sb = new StringBuilder();
                String line;
                while ((line = br.readLine()) != null) sb.append(line).append("\n");
                tvOutput.setText(sb.toString());
            } catch (IOException e) { e.printStackTrace(); }
        });
    }
}
```
* **For External Storage (Manual 2.2):** Replace `openFileOutput`/`openFileInput` with `File extFile = new File(getExternalFilesDir("MyDir"), "hello.txt");` and use `new FileOutputStream(extFile)` / `new FileInputStream(extFile)`.


---


## 4. SQLite Database (Employee & Student CRUD + Search)
* **App to Open:** Android Studio.
* **How to Launch/Start:** Right-click package **`com.example.myapplication`** -> **New** -> **Java Class** -> Name: **`DatabaseHelper`**.
* **Failsafe/Troubleshooting:** If you change columns in `CREATE TABLE` after running the app once, either **uninstall the app** from the emulator or increment the database version number (`1` -> `2`) in `super(context, "ExamDB", null, 2);`.


### Execution: Employee CRUD (`empno, empname, age, salary, dept`) & Student Insert/Search (`rollno, name, gender, marks`) (PYQ Paper 1 Q1.A, Paper 2 Q1.A, Paper 4 Q1.A & Manual 2.5)
**`DatabaseHelper.java`** *(Supports both Employee CRUD and Student Search by Name—just keep or rename labels as needed)*
```java
package com.example.myapplication;

import android.content.ContentValues;
import android.content.Context;
import android.database.Cursor;
import android.database.sqlite.SQLiteDatabase;
import android.database.sqlite.SQLiteOpenHelper;

public class DatabaseHelper extends SQLiteOpenHelper {
    public static final String DB_NAME = "CompanyDB.db";
    public static final String TABLE_NAME = "records_table";

    public DatabaseHelper(Context context) {
        super(context, DB_NAME, null, 1);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        // Columns work for Employee (empno, empname, age, salary, dept) OR Student (rollno, name, gender, marks1_2, marks3)
        db.execSQL("CREATE TABLE " + TABLE_NAME + " (ID INTEGER PRIMARY KEY, NAME TEXT, FIELD3 TEXT, FIELD4 TEXT, FIELD5 TEXT)");
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS " + TABLE_NAME);
        onCreate(db);
    }

    // 1. CREATE / INSERT
    public boolean insertRecord(String id, String name, String f3, String f4, String f5) {
        SQLiteDatabase db = this.getWritableDatabase();
        ContentValues cv = new ContentValues();
        cv.put("ID", id);
        cv.put("NAME", name);
        cv.put("FIELD3", f3);
        cv.put("FIELD4", f4);
        cv.put("FIELD5", f5);
        return db.insert(TABLE_NAME, null, cv) != -1;
    }

    // 2. UPDATE (PYQ Paper 1 Q1.A & Paper 2 Q1.A)
    public boolean updateRecord(String id, String name, String f3, String f4, String f5) {
        SQLiteDatabase db = this.getWritableDatabase();
        ContentValues cv = new ContentValues();
        cv.put("NAME", name);
        cv.put("FIELD3", f3);
        cv.put("FIELD4", f4);
        cv.put("FIELD5", f5);
        return db.update(TABLE_NAME, cv, "ID = ?", new String[]{id}) > 0;
    }

    // 3. DELETE
    public int deleteRecord(String id) {
        SQLiteDatabase db = this.getWritableDatabase();
        return db.delete(TABLE_NAME, "ID = ?", new String[]{id});
    }

    // 4. READ ALL
    public Cursor getAllRecords() {
        return this.getReadableDatabase().rawQuery("SELECT * FROM " + TABLE_NAME, null);
    }

    // 5. SEARCH BY NAME (PYQ Paper 4 Q1.A)
    public Cursor searchByName(String name) {
        return this.getReadableDatabase().rawQuery("SELECT * FROM " + TABLE_NAME + " WHERE NAME LIKE ?", new String[]{"%" + name + "%"});
    }
}
```

**`res/layout/activity_main.xml`**
```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <EditText android:id="@+id/etId" android:layout_width="match_parent" android:layout_height="wrap_content" android:hint="Emp No / Roll No" android:inputType="number" />
        <EditText android:id="@+id/etName" android:layout_width="match_parent" android:layout_height="wrap_content" android:hint="Name" />
        <EditText android:id="@+id/etF3" android:layout_width="match_parent" android:layout_height="wrap_content" android:hint="Age / Gender" />
        <EditText android:id="@+id/etF4" android:layout_width="match_parent" android:layout_height="wrap_content" android:hint="Salary / Marks (Sub 1,2)" />
        <EditText android:id="@+id/etF5" android:layout_width="match_parent" android:layout_height="wrap_content" android:hint="Dept / Marks (Sub 3)" />

        <Button android:id="@+id/btnInsert" android:layout_width="match_parent" android:layout_height="wrap_content" android:text="Insert Record" />
        <Button android:id="@+id/btnUpdate" android:layout_width="match_parent" android:layout_height="wrap_content" android:text="Update Record" />
        <Button android:id="@+id/btnDelete" android:layout_width="match_parent" android:layout_height="wrap_content" android:text="Delete Record" />
        <Button android:id="@+id/btnViewAll" android:layout_width="match_parent" android:layout_height="wrap_content" android:text="View All Records" />
        <Button android:id="@+id/btnSearch" android:layout_width="match_parent" android:layout_height="wrap_content" android:text="Search By Name" />
    </LinearLayout>
</ScrollView>
```

**`MainActivity.java`**
```java
package com.example.myapplication;

import android.database.Cursor;
import android.os.Bundle;
import android.widget.*;
import androidx.appcompat.app.AlertDialog;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {
    EditText etId, etName, etF3, etF4, etF5;
    DatabaseHelper db;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        db = new DatabaseHelper(this);
        etId = findViewById(R.id.etId);
        etName = findViewById(R.id.etName);
        etF3 = findViewById(R.id.etF3);
        etF4 = findViewById(R.id.etF4);
        etF5 = findViewById(R.id.etF5);

        findViewById(R.id.btnInsert).setOnClickListener(v -> {
            boolean ok = db.insertRecord(etId.getText().toString(), etName.getText().toString(),
                    etF3.getText().toString(), etF4.getText().toString(), etF5.getText().toString());
            Toast.makeText(this, ok ? "Inserted!" : "Insert Failed", Toast.LENGTH_SHORT).show();
        });

        findViewById(R.id.btnUpdate).setOnClickListener(v -> {
            boolean ok = db.updateRecord(etId.getText().toString(), etName.getText().toString(),
                    etF3.getText().toString(), etF4.getText().toString(), etF5.getText().toString());
            Toast.makeText(this, ok ? "Updated!" : "Update Failed", Toast.LENGTH_SHORT).show();
        });

        findViewById(R.id.btnDelete).setOnClickListener(v -> {
            int rows = db.deleteRecord(etId.getText().toString());
            Toast.makeText(this, rows > 0 ? "Deleted!" : "Delete Failed", Toast.LENGTH_SHORT).show();
        });

        findViewById(R.id.btnViewAll).setOnClickListener(v -> displayCursor(db.getAllRecords()));
        findViewById(R.id.btnSearch).setOnClickListener(v -> displayCursor(db.searchByName(etName.getText().toString())));
    }

    private void displayCursor(Cursor c) {
        if (c.getCount() == 0) {
            showDialog("Result", "No Records Found");
            return;
        }
        StringBuilder sb = new StringBuilder();
        while (c.moveToNext()) {
            sb.append("ID: ").append(c.getString(0))
              .append("\nName: ").append(c.getString(1))
              .append("\nAge/Gender: ").append(c.getString(2))
              .append("\nSalary/Marks1-2: ").append(c.getString(3))
              .append("\nDept/Marks3: ").append(c.getString(4)).append("\n\n");
        }
        showDialog("Database Records", sb.toString());
    }

    private void showDialog(String title, String msg) {
        new AlertDialog.Builder(this).setTitle(title).setMessage(msg).setPositiveButton("OK", null).show();
    }
}
```


---


## 5. Android Graphics (Shapes & Colors), Animations, Multimedia & Location
* **App to Open:** Android Studio.
* **How to Launch/Start:** Open **`MainActivity.java`** and **`res/layout/activity_main.xml`**.
* **Failsafe/Troubleshooting:** For XML animations, right-click **`res`** -> **New** -> **Android Resource Directory** -> Resource type: **`anim`** -> Click **OK** before creating animation XML files.


### Execution: Display Different Shapes and Colors using Graphics / Canvas (PYQ Paper 1 Q1.B)
**`MainActivity.java`** *(No XML changes needed—sets custom `View` directly in `setContentView`)*
```java
package com.example.myapplication;

import android.content.Context;
import android.graphics.Canvas;
import android.graphics.Color;
import android.graphics.Paint;
import android.os.Bundle;
import android.view.View;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(new ShapesView(this)); // Render custom graphics Canvas directly
    }

    class ShapesView extends View {
        Paint paint = new Paint();

        public ShapesView(Context context) { super(context); }

        @Override
        protected void onDraw(Canvas canvas) {
            super.onDraw(canvas);
            canvas.drawColor(Color.WHITE); // Background color

            // 1. Red Circle
            paint.setColor(Color.RED);
            canvas.drawCircle(250, 250, 120, paint);

            // 2. Blue Rectangle
            paint.setColor(Color.BLUE);
            canvas.drawRect(100, 450, 450, 700, paint);

            // 3. Green Oval
            paint.setColor(Color.GREEN);
            canvas.drawOval(100, 780, 500, 980, paint);

            // 4. Magenta Line
            paint.setColor(Color.MAGENTA);
            paint.setStrokeWidth(12f);
            canvas.drawLine(100, 1080, 600, 1080, paint);
        }
    }
}
```


### Execution: Move Image X to Y Direction (Translate) AND Expand/Shrink Image (Scale Animation) (PYQ Paper 3 Q1.A & Paper 8 Q1.B & Manual 3.3)
**`res/layout/activity_main.xml`**
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="20dp">

    <ImageView
        android:id="@+id/imgTarget"
        android:layout_width="150dp"
        android:layout_height="150dp"
        android:src="@mipmap/ic_launcher" />

    <Button android:id="@+id/btnMoveXY" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Move X to Y" android:layout_marginTop="30dp" />
    <Button android:id="@+id/btnExpand" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Expand (Scale Up)" />
    <Button android:id="@+id/btnShrink" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Shrink (Scale Down)" />
</LinearLayout>
```

**`MainActivity.java`** *(Uses built-in `TranslateAnimation` and `ScaleAnimation` in Java so you don't even need `res/anim/` XML files)*
```java
package com.example.myapplication;

import android.os.Bundle;
import android.view.animation.ScaleAnimation;
import android.view.animation.TranslateAnimation;
import android.widget.ImageView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {
    ImageView imgTarget;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        imgTarget = findViewById(R.id.imgTarget);

        // 1. Move image from X direction to Y direction (PYQ Paper 3 Q1.A)
        findViewById(R.id.btnMoveXY).setOnClickListener(v -> {
            TranslateAnimation move = new TranslateAnimation(0, 250, 0, 350); // fromX, toX, fromY, toY
            move.setDuration(1500);
            move.setFillAfter(true);
            imgTarget.startAnimation(move);
        });

        // 2. Scale Animation: Expand image (PYQ Paper 8 Q1.B)
        findViewById(R.id.btnExpand).setOnClickListener(v -> {
            ScaleAnimation expand = new ScaleAnimation(1f, 2.0f, 1f, 2.0f, 75f, 75f);
            expand.setDuration(1000);
            expand.setFillAfter(true);
            imgTarget.startAnimation(expand);
        });

        // 3. Scale Animation: Shrink image (PYQ Paper 8 Q1.B)
        findViewById(R.id.btnShrink).setOnClickListener(v -> {
            ScaleAnimation shrink = new ScaleAnimation(1f, 0.4f, 1f, 0.4f, 75f, 75f);
            shrink.setDuration(1000);
            shrink.setFillAfter(true);
            imgTarget.startAnimation(shrink);
        });
    }
}
```


### Execution: Audio (`MediaPlayer`), Video (`VideoView`) & GPS Location (Manual 3.1, 3.2, 3.5, 3.6)
```java
// 1. Audio Play/Pause/Stop (Manual 3.1 - Place song.mp3 inside res/raw/song.mp3):
MediaPlayer mp = MediaPlayer.create(this, R.raw.song);
btnPlay.setOnClickListener(v -> mp.start());
btnPause.setOnClickListener(v -> mp.pause());
btnStop.setOnClickListener(v -> { mp.stop(); mp.prepareAsync(); });

// 2. Video with MediaController (Manual 3.2 - Place video.mp4 inside res/raw/video.mp4):
VideoView vv = findViewById(R.id.videoView);
vv.setVideoURI(Uri.parse("android.resource://" + getPackageName() + "/" + R.raw.video));
MediaController mc = new MediaController(this);
vv.setMediaController(mc);
vv.start();

// 3. Location & Reverse Geocoding (Manual 3.5 & 3.6 - Add play-services-location dependency):
FusedLocationProviderClient client = LocationServices.getFusedLocationProviderClient(this);
client.getLastLocation().addOnSuccessListener(this, loc -> {
    if (loc != null) {
        tvLoc.setText("Lat: " + loc.getLatitude() + ", Lng: " + loc.getLongitude());
        // Reverse Geocoding:
        Geocoder geo = new Geocoder(this, Locale.getDefault());
        List<Address> list = geo.getFromLocation(loc.getLatitude(), loc.getLongitude(), 1);
        if (!list.isEmpty()) tvLoc.append("\nAddress: " + list.get(0).getAddressLine(0));
    }
});
```


---


## 6. Android REST API & JSON Parsing (Volley, Retrofit, JSONObject)
* **App to Open:** Android Studio.
* **How to Launch/Start:**
  1. Add `<uses-permission android:name="android.permission.INTERNET" />` in **`AndroidManifest.xml`**.
  2. Open **`app/build.gradle.kts`** (or **`app/build.gradle`**), add the required library inside `dependencies { ... }`, and click **Sync Now**:
     ```kotlin
     // For Volley (PYQ Paper 5 Q1.A):
     implementation("com.android.volley:volley:1.2.1")

     // For Retrofit (PYQ Paper 7 Q1.A):
     implementation("com.squareup.retrofit2:retrofit:2.9.0")
     implementation("com.squareup.retrofit2:converter-gson:2.9.0")

     // For OkHttp (Manual 4.1):
     implementation("com.squareup.okhttp3:okhttp:4.12.0")
     implementation("com.google.code.gson:gson:2.10.1")
     ```
* **Failsafe/Troubleshooting:** If the exam lab PC has no internet or the API URL is blocked, use the **Parse JSON Object** code below—it works 100% offline.


### Execution: Parse a JSON Object (PYQ Paper 10 Q1.B - Works 100% Offline)
**`MainActivity.java`** *(Uses a `TextView` with ID `tvJson` in `activity_main.xml`)*
```java
package com.example.myapplication;

import android.os.Bundle;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;
import org.json.JSONObject;

public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        TextView tvJson = findViewById(R.id.tvJson);

        String jsonString = "{\"empno\":101, \"empname\":\"Shreyash\", \"salary\":75000, \"dept\":\"MCA\"}";
        try {
            JSONObject obj = new JSONObject(jsonString); // Parse JSON Object
            String display = "Emp No: " + obj.getInt("empno") +
                             "\nName: " + obj.getString("empname") +
                             "\nSalary: " + obj.getInt("salary") +
                             "\nDepartment: " + obj.getString("dept");
            tvJson.setText(display);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```


### Execution: Retrieve Values from Network using Volley Library (PYQ Paper 5 Q1.A & Manual 4.2)
**`res/layout/activity_main.xml`**
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">
    <ListView android:id="@+id/listView" android:layout_width="match_parent" android:layout_height="match_parent" />
</LinearLayout>
```

**`MainActivity.java`**
```java
package com.example.myapplication;

import android.os.Bundle;
import android.widget.*;
import androidx.appcompat.app.AppCompatActivity;
import com.android.volley.Request;
import com.android.volley.RequestQueue;
import com.android.volley.toolbox.JsonArrayRequest;
import com.android.volley.toolbox.Volley;
import org.json.JSONObject;
import java.util.ArrayList;

public class MainActivity extends AppCompatActivity {
    ListView listView;
    ArrayList<String> items = new ArrayList<>();
    ArrayAdapter<String> adapter;
    String URL = "https://api.github.com/users"; // Or https://jsonplaceholder.typicode.com/users

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        listView = findViewById(R.id.listView);
        adapter = new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, items);
        listView.setAdapter(adapter);

        RequestQueue queue = Volley.newRequestQueue(this);
        JsonArrayRequest request = new JsonArrayRequest(Request.Method.GET, URL, null,
                response -> {
                    try {
                        for (int i = 0; i < response.length(); i++) {
                            JSONObject obj = response.getJSONObject(i);
                            items.add("ID: " + obj.getInt("id") + " | User: " + obj.getString("login"));
                        }
                        adapter.notifyDataSetChanged();
                    } catch (Exception e) { e.printStackTrace(); }
                },
                error -> Toast.makeText(this, "Volley Error!", Toast.LENGTH_SHORT).show()
        );
        queue.add(request);
    }
}
```


### Execution: Retrieve Employee / User Info using Retrofit Library (PYQ Paper 7 Q1.A & Manual 4.3)
**`MainActivity.java`** *(Uses the same `ListView` layout `activity_main.xml` above)*
```java
package com.example.myapplication;

import android.os.Bundle;
import android.widget.*;
import androidx.appcompat.app.AppCompatActivity;
import java.util.ArrayList;
import java.util.List;
import retrofit2.*;
import retrofit2.converter.gson.GsonConverterFactory;
import retrofit2.http.GET;

public class MainActivity extends AppCompatActivity {
    ListView listView;
    ArrayAdapter<String> adapter;
    ArrayList<String> employeeList = new ArrayList<>();

    // Step 1: Model Class (Maps JSON fields from api.github.com/users)
    public class EmployeeModel {
        private int id;
        private String login;
        public int getId() { return id; }
        public String getLogin() { return login; }
    }

    // Step 2: Retrofit API Interface
    public interface ApiService {
        @GET("users")
        Call<List<EmployeeModel>> getEmployees();
    }

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        listView = findViewById(R.id.listView);
        adapter = new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, employeeList);
        listView.setAdapter(adapter);

        // Step 3: Build Retrofit & Execute Call
        Retrofit retrofit = new Retrofit.Builder()
                .baseUrl("https://api.github.com/") // Must end with /
                .addConverterFactory(GsonConverterFactory.create())
                .build();

        ApiService api = retrofit.create(ApiService.class);
        api.getEmployees().enqueue(new Callback<List<EmployeeModel>>() {
            @Override
            public void onResponse(Call<List<EmployeeModel>> call, Response<List<EmployeeModel>> response) {
                if (response.isSuccessful() && response.body() != null) {
                    for (EmployeeModel emp : response.body()) {
                        employeeList.add("Emp ID: " + emp.getId() + " | Name: " + emp.getLogin());
                    }
                    adapter.notifyDataSetChanged();
                }
            }
            @Override
            public void onFailure(Call<List<EmployeeModel>> call, Throwable t) {
                Toast.makeText(MainActivity.this, "Error: " + t.getMessage(), Toast.LENGTH_SHORT).show();
            }
        });
    }
}
```


---


## 7. Flutter Applications (Simple App, BottomNavigationBar, REST API & SQFlite)
* **App to Open:** Android Studio (with Flutter plugin) OR VS Code.
* **How to Launch/Start:** Open **`lib/main.dart`**, replace the code, select **Chrome (web)** or **Android Emulator** from the top device dropdown, and click **Run (▶)** (or type `flutter run` in terminal).
* **Failsafe/Troubleshooting:** If Android Emulator is slow or stuck for Flutter, select **Chrome (web)** or **Windows (desktop)** as the target device—it launches in 5 seconds. When adding `http` or `sqflite` in **`pubspec.yaml`**, click **Pub get** (or run `flutter pub get` in Terminal).


### Execution: Create a Simple Flutter Application + BottomNavigationBar (PYQ Paper 2 Q1.B & Paper 6 Q1.B)
**`lib/main.dart`** *(Solves both "Create a simple Flutter application" and "Create Flutter app to show BottomNavigationBar" in one clean file)*
```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      debugShowCheckedModeBanner: false,
      home: BottomNavDemo(),
    );
  }
}

class BottomNavDemo extends StatefulWidget {
  const BottomNavDemo({super.key});

  @override
  State<BottomNavDemo> createState() => _BottomNavDemoState();
}

class _BottomNavDemoState extends State<BottomNavDemo> {
  int _selectedIndex = 0;

  // Screens for each tab
  static const List<Widget> _pages = <Widget>[
    Center(child: Text('Home Screen', style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold))),
    Center(child: Text('Search Screen', style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold))),
    Center(child: Text('Profile Screen', style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold))),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Flutter BottomNavigationBar App'),
        backgroundColor: Colors.blue,
      ),
      body: _pages[_selectedIndex], // Display active tab screen
      bottomNavigationBar: BottomNavigationBar(
        currentIndex: _selectedIndex,
        selectedItemColor: Colors.blue,
        onTap: (int index) {
          setState(() {
            _selectedIndex = index; // Update selected tab index
          });
        },
        items: const [
          BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Home'),
          BottomNavigationBarItem(icon: Icon(Icons.search), label: 'Search'),
          BottomNavigationBarItem(icon: Icon(Icons.person), label: 'Profile'),
        ],
      ),
    );
  }
}
```


### Execution: Flutter Application to Demonstrate REST API (PYQ Paper 9 Q1.A & Manual 6.1)
1. **Open `pubspec.yaml`** -> Under `dependencies:`, add `http:` aligned with `flutter:`:
   ```yaml
   dependencies:
     flutter:
       sdk: flutter
     http: ^1.2.0
   ```
   Click **Pub get** at the top right.

2. **Open `lib/main.dart`**:
```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

void main() => runApp(const MaterialApp(
      debugShowCheckedModeBanner: false,
      home: RestApiDemo(),
    ));

class RestApiDemo extends StatefulWidget {
  const RestApiDemo({super.key});

  @override
  State<RestApiDemo> createState() => _RestApiDemoState();
}

class _RestApiDemoState extends State<RestApiDemo> {
  List data = [];

  Future<void> fetchPosts() async {
    final response = await http.get(
      Uri.parse("https://jsonplaceholder.typicode.com/posts"),
      headers: {"Accept": "application/json"},
    );
    if (response.statusCode == 200) {
      setState(() {
        data = json.decode(response.body); // Decode JSON list
      });
    }
  }

  @override
  void initState() {
    super.initState();
    fetchPosts(); // Fetch data on startup
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text("Flutter REST API Demo"), backgroundColor: Colors.blue),
      body: ListView.builder(
        itemCount: data.length,
        itemBuilder: (context, index) {
          return Card(
            margin: const EdgeInsets.all(8),
            child: ListTile(
              leading: CircleAvatar(child: Text("${data[index]['id']}")),
              title: Text(data[index]["title"], style: const TextStyle(fontWeight: FontWeight.bold)),
              subtitle: Text(data[index]["body"]),
            ),
          );
        },
      ),
    );
  }
}
```


### Execution: Other Flutter Syllabus Modules (Manual 5.3, 5.4, 5.5, 5.6, 6.2)
```dart
// 1. Change Background Color Stateful Widget (Manual 5.4):
Color bg = Colors.yellow;
// Inside Scaffold:
body: Container(color: bg),
floatingActionButton: FloatingActionButton(
  onPressed: () => setState(() => bg = (bg == Colors.yellow) ? Colors.red : Colors.yellow),
  child: const Icon(Icons.color_lens),
),

// 2. Navigate First Screen to Second Screen (Manual 5.6):
Navigator.push(context, MaterialPageRoute(builder: (context) => const SecondRoute()));
// To go back from SecondRoute:
Navigator.pop(context);

// 3. JSON Serialization & Deserialization (Manual 6.2):
Map<String, dynamic> userMap = {"id": "1", "fullname": "Shreyash", "email": "shreyash@gmail.com"};
String jsonStr = jsonEncode(userMap); // Serialize Map -> JSON String
Map<String, dynamic> decoded = jsonDecode(jsonStr); // Deserialize JSON String -> Map
```
