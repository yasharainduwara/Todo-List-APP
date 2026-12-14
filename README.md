# Notes / Todo List: Android App

A simple native Android app for creating, viewing, editing and deleting notes, stored locally on the device with SQLite.

## Features

- Add a note with a title and content
- List all notes in a `RecyclerView`
- Tap a note to edit it, or delete it from the list
- Data stays on the device in a local SQLite database (`notesapp.db`)

## Stack

| | |
|---|---|
| Language | Kotlin |
| UI | XML layouts + View Binding, RecyclerView |
| Storage | SQLite via `SQLiteOpenHelper` |
| Min / target SDK | 24 / 34 |
| Build | Gradle (Kotlin DSL), Android Gradle Plugin 8.2 |

## Structure

```
app/src/main/java/com/example/myapplicationnewtaskmanagement/
  MainActivity.kt          note list
  AddNoteActivity.kt       create a note
  UpdateNoteActivity.kt    edit a note
  NotesAdapter.kt          RecyclerView adapter (edit / delete actions)
  NoteDataBaseHelper.kt    SQLite CRUD (insert, getAll, getById, update, delete)
  Note.kt                  data class
```

## Run

Open the project in Android Studio and run it on an emulator or a device with Android 7.0 (API 24) or later. Or build from the command line:

```bash
./gradlew assembleDebug
```
