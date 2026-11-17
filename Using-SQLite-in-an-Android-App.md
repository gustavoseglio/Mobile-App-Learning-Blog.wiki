# Using SQLite in an Android App

## Introduction
SQLite is a database that stores information on a device. In this guide, we will use a scheduling app called SyncShift to explain how to save, view, edit, and delete shifts.

## Step 1: Plan the Screens with Wireframes
A wireframe is a basic sketch of an app screen. Before coding, sketch these two screens:

- **Schedule screen:** Displays saved shifts and an Add Shift button.
- **Add Shift screen:** Includes fields for the date, start time, end time, and a Save button.

Include a place for error messages, such as “End time must be after start time.” Wireframes help connect what users see to the information the database stores.

## Step 2: Plan the Database
A database table organizes information into rows and columns. Each row represents one shift.

Create a table called `shifts` with these columns:

| Column | Data Type | Purpose |
|--------|-----------|---------|
| `_id` | INTEGER PRIMARY KEY | Identifies each shift |
| `shift_date` | TEXT | Stores the date |
| `start_time` | TEXT | Stores the start time |
| `end_time` | TEXT | Stores the end time |

For this exercise, use dates in `YYYY-MM-DD` format and times in `HH:mm` format. Assume each shift starts and ends on the same day.

## Step 3: Create the Database
In Android Studio, create a Java class called `ShiftDbHelper` that extends `SQLiteOpenHelper`.

Add your project's package statement above this code:

    import android.content.Context;
    import android.database.sqlite.SQLiteDatabase;
    import android.database.sqlite.SQLiteOpenHelper;

    public class ShiftDbHelper extends SQLiteOpenHelper {

        public ShiftDbHelper(Context context) {
            super(context, "syncshift.db", null, 1);
        }

        @Override
        public void onCreate(SQLiteDatabase db) {
            db.execSQL(
                "CREATE TABLE shifts (" +
                "_id INTEGER PRIMARY KEY, " +
                "shift_date TEXT NOT NULL, " +
                "start_time TEXT NOT NULL, " +
                "end_time TEXT NOT NULL)"
            );
        }

        @Override
        public void onUpgrade(SQLiteDatabase db,
                              int oldVersion,
                              int newVersion) {
            // Add a migration here if the schema changes.
        }
    }

The `onCreate()` method creates the table when the database is first opened. If you change its structure later, increase the database version and add migration instructions to preserve existing data.

## Step 4: Save a Shift
Use `ContentValues` to organize the information before inserting it.

The following example belongs in a background task, where `context` is an Android Context:

    ShiftDbHelper helper = new ShiftDbHelper(context);
    SQLiteDatabase db = helper.getWritableDatabase();

    android.content.ContentValues values =
        new android.content.ContentValues();

    values.put("shift_date", "2026-11-20");
    values.put("start_time", "09:00");
    values.put("end_time", "13:00");

    long shiftId = db.insert("shifts", null, values);

The returned `shiftId` identifies the new record. A result of `-1` means the insert failed.

In the app, replace the sample values with validated information from the Add Shift screen.

## Step 5: View, Edit, and Delete Shifts
The four basic database actions are called CRUD:

| Action | Meaning | Android Method |
|--------|---------|----------------|
| Create | Save a new shift | `insert()` |
| Read | Display saved shifts | `query()` |
| Update | Change an existing shift | `update()` |
| Delete | Remove a shift | `delete()` |

Use the selected shift's ID when editing or deleting it. Pass variable values through selection arguments instead of adding user input directly to SQL.

Close a query's `Cursor` after reading its results. Run database operations on a background thread so the screen stays responsive.

## Step 6: Test the App
Check that:

- A saved shift appears on the schedule screen.
- The shift remains after closing and reopening the app.
- Editing changes the correct shift.
- Deleting removes only the selected shift.
- Missing information and invalid times produce an error message.

For larger projects, Google recommends Room, which provides an easier way to work with SQLite.

## Step 7: Explore Cloud Storage with GCP Credits
SQLite stores information locally. For an optional cloud exercise:

1. Create a Firebase project.
2. Set up a Firestore database.
3. Configure authentication and access rules.
4. Add fictional shift information.
5. Retrieve the information from another test device.

This activity demonstrates cloud storage. It does not automatically synchronize your SQLite database with Firestore.

Check whether your course-provided GCP credits cover the service. Set budget alerts and monitor usage because alerts do not automatically stop spending.

## Databases and Forensics
Database records can help explain activity in an app. For example, a change-history feature could record which account edited a shift and when.

For a classroom activity, use fictional data and compare a shift before and after an edit. A normal shifts table does not automatically keep previous versions; that history must be designed separately.

## References
- Google. (n.d.). *Save data using SQLite*. https://developer.android.com/training/data-storage/sqlite
- Google. (n.d.). *Guide to app architecture*. https://developer.android.com/topic/architecture
- Google. (n.d.). *Get started with Firestore*. https://firebase.google.com/docs/firestore/quickstart
- Google Cloud. (n.d.). *Firestore pricing*. https://cloud.google.com/firestore/pricing
- Grover, J. (2013). Android forensics: Automated data collection and reporting from a mobile device. *Digital Investigation, 10*, S12–S20. https://doi.org/10.1016/j.diin.2013.06.002