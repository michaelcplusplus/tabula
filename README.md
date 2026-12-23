# Tabula – User Manual

[![Google Play](https://img.shields.io/badge/Google%20Play-Download-01875F?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=de.mlauer.dbase)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=de.mlauer.dbase)
[![Version](https://img.shields.io/badge/Version-0.6-5C6BC0)](https://github.com/michaelcplusplus/tabula)
[![Offline](https://img.shields.io/badge/Offline-SQLite-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Languages](https://img.shields.io/badge/UI-EN%20%7C%20DE-455A64)](#12-supported-languages)
[![License](https://img.shields.io/badge/Docs%20License-Apache--2.0-blue.svg)](LICENSE)

This repository contains the **official user manual for Tabula**, a no-code, offline, relational personal database manager for Android inspired by HanDBase.

Design custom tables and forms directly on your device, link records across tables, build calculated formula fields (including sequential `PREV()` deltas), save filtered and sorted views with custom column layouts, import/export CSV and JSON packages, and back up your entire database—with **no cloud account required** and **no extra storage permissions**.

> **Download Tabula:** [Get it on Google Play](https://play.google.com/store/apps/details?id=de.mlauer.dbase) *(Android 8.0 or newer)*

---

## Table of Contents

1. [Overview & Key Features](#1-overview--key-features)
2. [Getting Started & Table Management](#2-getting-started--table-management)
   - [Creating a New Table](#creating-a-new-table)
   - [Organizing Tables with Categories](#organizing-tables-with-categories)
   - [Table Actions: Rename, Copy & Delete](#table-actions-rename-copy--delete)
3. [Table Designer & Field Types](#3-table-designer--field-types)
   - [Supported Field Types](#supported-field-types)
   - [Configuring Field Settings](#configuring-field-settings)
   - [Reordering Fields & Field Type Conversion](#reordering-fields--field-type-conversion)
4. [Data Entry & Relational Links](#4-data-entry--relational-links)
   - [Record Forms](#record-forms)
   - [Relational Link Fields & Link Picker](#relational-link-fields--link-picker)
   - [Coupled (Master-Follower) Link Fields](#coupled-master-follower-link-fields)
   - [Relational Navigation](#relational-navigation)
5. [Record Grid, Column Options & Bulk Actions](#5-record-grid-column-options--bulk-actions)
   - [Horizontal Scrolling Data Grid](#horizontal-scrolling-data-grid)
   - [Inline Checkbox Editing](#inline-checkbox-editing)
   - [Column Header Options & Analytics Reports](#column-header-options--analytics-reports)
   - [Managing Column Visibility & Column Order](#managing-column-visibility--column-order)
   - [Bulk Record Deletion](#bulk-record-deletion)
6. [Saved Views, Multi-Condition Filters & Multi-Field Sorting](#6-saved-views-multi-condition-filters--multi-field-sorting)
   - [Creating & Managing Saved Views](#creating--managing-saved-views)
   - [Multi-Condition Filter Dialog](#multi-condition-filter-dialog)
   - [Multi-Field Sorting](#multi-field-sorting)
7. [Calculated Fields & Formula Engine](#7-calculated-fields--formula-engine)
   - [Operators & Date Arithmetic](#operators--date-arithmetic)
   - [Functions Reference](#functions-reference)
   - [Sequential Tracking with PREV()](#sequential-tracking-with-prev)
   - [Formula Rules & Limitations](#formula-rules--limitations)
8. [CSV Import & Export Wizard](#8-csv-import--export-wizard)
   - [Importing CSV into a New Table](#importing-csv-into-a-new-table)
   - [Importing CSV into an Existing Table](#importing-csv-into-an-existing-table)
   - [Key Field Checkbox & Duplicate Prevention](#key-field-checkbox--duplicate-prevention)
   - [CSV Export Options](#csv-export-options)
9. [JSON Package Export & Import](#9-json-package-export--import)
   - [Exporting a JSON Package](#exporting-a-json-package)
   - [Importing a JSON Package](#importing-a-json-package)
10. [Database Backup & Restoration](#10-database-backup--restoration)
11. [Tips & Best Practices](#11-tips--best-practices)
12. [Supported Languages](#12-supported-languages)
13. [Planned Improvements & Known Limitations](#13-planned-improvements--known-limitations)
14. [Feedback & Support](#14-feedback--support)
15. [License](#15-license)

---

## 1. Overview & Key Features

![Main Screen – Tables List](docs/screenshots/01_main_screen.png)

**Tabula** gives you a complete, offline mobile database right in your pocket:

- **No-Code Database Design**: Create, rename, copy, and delete tables and fields whenever your needs change.
- **10 Base Field Types + Calculated Fields**: Text, Note, Integer, Decimal, Currency, Date, Time, Checkbox, Choice List, Relational Link, plus dynamic Formula fields.
- **Relational & Coupled Links**: Connect records across tables with direct ID entry or a searchable picker (up to 100 matches), add read-only follower fields bound to a master link, and jump straight to linked records.
- **Formula Engine**: Arithmetic, modulo, text concatenation, date arithmetic, comparisons, `IF` logic, `ROUND`, `FLOOR`, `ABS`, `MIN`, `MAX`, `LEN`, `UPPER`, `LOWER`, `TODAY`, `YEAR`, `MONTH`, `DAY`, `WDAY`, and sequential delta tracking via `PREV()`.
- **Saved Views & Per-View Layouts**: Store filters, multi-field sorting, visible columns, column order, and custom column widths under named views—and automatically remember the last used view per table.
- **Interactive Data Grid**: Sticky header, horizontal scrolling, instant inline checkbox toggling, and real-time column analytics reports (Count, Sum, Average, Min, Max).
- **Bulk Record Deletion**: Delete all records in a table or only the records matching the active filter range.
- **CSV Import & Export Wizard**: Auto-detect encoding and delimiters, guess column types for new tables, map columns with duplicate-preventing Key Fields, resolve linked records, and export either the full table or the current view.
- **Recursive JSON Package Sharing**: Export table designs, categories, formulas, saved views, all linked target tables, and optional records into a single shareable `.json` file—with automatic ID remapping on import so existing tables are never overwritten.
- **Full `.db` Backup & Restore**: Create and restore verified database backups using Android's system file picker, with an automatic internal safety copy and rollback protection.
- **Offline & Private**: All data stays locally on your device, with no internet access required, no storage permissions needed, and full **English** and **German** interface support.

---

## 2. Getting Started & Table Management

Install **Tabula** from [Google Play](https://play.google.com/store/apps/details?id=de.mlauer.dbase) on any device running **Android 8.0 or newer**.

### Creating a New Table

![New Table Dialog](docs/screenshots/02_create_table.png)

1. Launch **Tabula** to open the **Tables** list.
2. Tap the floating **`+`** button at the bottom right.
3. Enter a table name (e.g., *Inventory*, *Customers*, or *Mileage Log*) and tap **Create**.
4. The **Table Designer** opens automatically so you can start adding fields.

### Organizing Tables with Categories

![Category Management](docs/screenshots/03_categories.png)

Keep larger collections of tables organized into categories (e.g., *Work*, *Personal*, *Finance*):

- **Category Filter Dropdown**: Filter the main list by *All Categories*, *Uncategorized*, or a specific category. Your selected filter is saved inside the database, so it is preserved across app restarts and backups.
- **Assigning a Category**: Long-press any table and choose **Assign category…** to pick an existing category or create a new one inline.
- **Managing Categories**: Open the main menu (**⋮**) → **Manage categories…** to create, rename, or delete categories. Category names are unique (ignoring upper/lower case). Deleting a category unassigns its tables without deleting any table data.
- **Automatic Assignment**: Creating a new table while a specific category filter is active automatically assigns the new table to that category.

### Table Actions: Rename, Copy & Delete

Long-press any table in the **Tables** list to open its action menu:

- **Rename table…**: Change the table name at any time without affecting records, formulas, or links.
- **Copy table…**: Duplicate the table structure with an optional **Include data** checkbox. Formulas, coupled links, and self-references are updated automatically for the copied table, while links to other tables remain intact. The category is kept; saved views are not copied.
- **Assign category…**: Move the table to another category or unassign it.
- **JSON export …**: Package the table (and all linked target tables) as a shareable `.json` file.
- **Delete table**: Permanently remove the table and its records. *(Tables referenced by a Link field in another table cannot be deleted until that link is removed.)*

---

## 3. Table Designer & Field Types

![Table Designer Screen](docs/screenshots/04_table_designer.png)

Open a table and choose **⋮ → Design table** to add, edit, reorder, or remove fields.

### Supported Field Types

Tabula provides **10 base field types**, plus **Calculated (Formula)** fields:

| Field Type | Description | Display / Behavior |
|---|---|---|
| **Text** | Short single-line text (names, codes, titles). | Plain text |
| **Note** | Multi-line text for longer descriptions. | Multi-line text |
| **Integer** | Whole numbers (counts, quantities). | Whole number |
| **Decimal** | Numbers with fractional values (weights, measurements). | Decimal number |
| **Currency** | Financial amounts stored accurately as cents to avoid rounding drift. | Shown with two decimal places in your device locale (no currency symbol appended). Formulas and reports use decimal currency units (e.g., `12.50`). |
| **Date** | Calendar dates. | Formatted using your device date format |
| **Time** | Clock times (`HH:mm`). | 24-hour time (`HH:mm`) |
| **Checkbox** | Boolean true/false toggle. | Interactive checkbox in both grid and forms |
| **Choice List** | Dropdown with predefined options. | Selected option text (options separated by `;` or line breaks) |
| **Link (ID)** | Relational reference to a record in another (or the same) table. | Displays the chosen field from the linked record |
| **Calculated (Formula)** | Dynamic read-only field computed via a formula expression. Result type can be *Text*, *Integer*, *Decimal*, or *Currency*. | Updated automatically; `PREV()` fields are computed on the fly |

### Configuring Field Settings

![Edit Field Dialog](docs/screenshots/05_field_settings.png)

Tap any field in the **Table Designer** to edit its properties:

- **Field Name**: Label displayed in forms, grid column headers, and CSV exports.
- **Required field**: Ensures the field cannot be left empty when saving records or importing CSV files.
- **Show in table view**: Controls whether the field appears by default in the table grid. *(Forms always show every field; at least one field must stay visible.)*
- **Choice List Options**: For *Choice list* fields, enter predefined values separated by semicolons (`;`) or line breaks.

### Reordering Fields & Field Type Conversion

- **Drag-and-Drop Reordering**: Long-press and drag a field to move it up or down. The designer order defines the default order in forms, grid views, and full-table CSV exports.
- **Field Type Conversion**: Select a new type in the **Edit Field** dialog and save. After a confirmation prompt, Tabula converts existing values to the new type. Incompatible values may change or become `0` (for example, converting *Text* to *Integer* turns non-numeric text into `0`, and *Date* converts to a numeric timestamp), so creating a backup beforehand is recommended.
  - Converting *away* from **Link** removes the link relationship and keeps existing record IDs as plain numbers.
  - New **Link** fields are created using **`+` (New Field)** rather than by converting an existing field.
  - Master link fields that have coupled follower fields cannot change type or be deleted until the followers are removed.

---

## 4. Data Entry & Relational Links

### Record Forms

![Record Entry Form](docs/screenshots/06_record_form.png)

- **Add a Record**: Tap **`+`** inside any open table.
- **Edit a Record**: Tap a record row in the grid to open its form.
- **Copy a Record**: Inside an open record form, tap **⋮ → Copy** to duplicate the values into a new unsaved record, then tap **Save**.
- **Delete a Record**: Inside an open record form, tap **⋮ → Delete** and confirm.
- **Unsaved Changes Protection**: Pressing **Back** with unsaved edits prompts an **Unsaved Changes** confirmation dialog (*Discard* / *Cancel*) so you don't accidentally save half-finished entries or lose your work.

### Relational Link Fields & Link Picker

![Link Picker Dialog](docs/screenshots/07_link_picker.png)

**Link** fields create relationships between tables:

1. In the **Table Designer**, tap **`+`**, choose **Link (ID)**, then select the **Target table** and **Display field** (the display field itself cannot be a Link field).
2. In a record form, a Link field provides:
   - A direct input box where you can enter a record ID.
   - An **eye/search icon** that opens the searchable **Link Picker** (shows up to **100** matching records sorted alphabetically).
3. Tabula tracks the relationship by record ID internally while displaying the readable label in grids, forms, filters, search, and CSV exports.

> [!NOTE]
> Deleting a linked target record automatically clears all Link and coupled follower fields pointing to it. Tables or display fields currently referenced by a Link cannot be deleted until the link is removed.

### Coupled (Master-Follower) Link Fields

Pull additional details from a linked record automatically without duplicating data:

- **Example**: When picking a *Customer* in an *Orders* record, automatically display that customer's *Phone* or *Email*.
- **Setup**: Add a second Link field pointing to the **same target table**, set **Inherit record from (coupled link)** to the primary (master) Link field, and pick the secondary display field.
- **Behavior**: Follower fields are read-only and update immediately in the form whenever the master link changes. Coupling one follower field to another follower (chaining) is not allowed.

### Relational Navigation

![Relational Navigation](docs/screenshots/08_relational_navigation.png)

- **From the Grid**: Linked cells appear highlighted in the accent color. Tapping a linked cell jumps straight to the target record's form; tapping anywhere else in the row opens the current record.
- **From a Form**: Tap the open/jump icon on any Link or follower field to open the target record. Pressing **Back** returns you to the original form with all unsaved inputs intact (even when creating a new record).

---

## 5. Record Grid, Column Options & Bulk Actions

![Interactive Record Grid](docs/screenshots/09_record_grid.png)

### Horizontal Scrolling Data Grid

- **Sticky Header**: Column titles remain pinned at the top while scrolling vertically.
- **Horizontal Scroll**: Scroll left and right to browse wide tables smoothly.
- **Full-Text Search**: Tap the search icon beside the View dropdown to filter matching records across the table (including linked display text).

### Inline Checkbox Editing

Checkbox fields render as interactive checkboxes right inside grid cells. Tapping toggles and saves immediately (reverting if saving fails). Active filters and sorting apply on the next reload; standard calculated fields refresh automatically for the toggled row.

### Column Header Options & Analytics Reports

![Column Options & Analytics Report](docs/screenshots/10_column_report.png)

Tap any column header to open its options dialog:

- **Column Width Slider**: Adjust width live from **50 dp to 400 dp**, with a **Reset width** button. Custom widths are saved with the active view.
- **Sort Ascending / Descending**: Quickly sort by the selected column (`↑ ASC` / `↓ DESC`). *(Hidden for virtual `PREV()` fields.)*
- **Move Left / Right**: Shift the column position (`◄ Move left` / `Move right ►`).
- **Summary Analytics Report**: Live statistics over the currently matching records (respecting active search and filters):
  - **Integer / Decimal / Currency**: Record count, non-empty count, **Sum**, **Average**, **Minimum**, and **Maximum**.
  - **Checkbox**: Checked vs. unchecked counts.
  - **Other fields**: Total matching record count.

### Managing Column Visibility & Column Order

![Show Columns & Column Order Dialogs](docs/screenshots/11_column_dialogs.png)

- **Show/hide columns**: Open **⋮ → Show/hide columns** to toggle which columns appear in the current view (at least one column must remain visible).
- **Adjust column order**: Tap **Order…** inside the Show Columns dialog to drag and drop columns or use up/down arrows. Tap **Default order** to reset to the Table Designer's field order.

### Bulk Record Deletion

![Delete Records Dialog](docs/screenshots/16_delete_records.png)

Open **⋮ → Delete records…** to delete multiple records safely with a confirmation prompt:

- **All Records**: Clears every record in the table while keeping its fields, views, and links intact.
- **Within Filter Range**: Deletes only the records matching the active search and filter conditions.

---

## 6. Saved Views, Multi-Condition Filters & Multi-Field Sorting

### Creating & Managing Saved Views

Saved views store a named combination of:
- Active filter conditions
- Multi-field sort rules
- Visible columns and their custom column order
- Custom column widths

*(The live search box text is intentionally excluded from saved views.)*

Tap the **View** bar at the top of the table to switch views, **Save current view as…**, **Update** an existing view, **Delete** a view, or return to the **Default view**. If your current state differs from the active saved view, the subtitle displays **`(modified)`**. Tabula remembers the last selected view per table, including across restarts and backups.

### Multi-Condition Filter Dialog

![Multi-Condition Filter Dialog](docs/screenshots/12_saved_views_filter.png)

Open **⋮ → Filter…** to combine any number of conditions using **AND** logic. Available operators adapt automatically to each field's type:

| Field Type | Available Operators |
|---|---|
| **Text / Note** | *contains*, *starts with*, *equals*, *does not equal*, *is empty*, *is not empty* |
| **Choice List** | *equals*, *does not equal*, *is empty*, *is not empty* (dropdown picker) |
| **Integer / Decimal / Currency / Time** | *equals*, *does not equal*, *less than*, *less than or equal*, *greater than*, *greater than or equal*, *is empty*, *is not empty* |
| **Date** | *is on*, *is not on*, *before*, *on or before*, *after*, *on or after*, *is empty*, *is not empty* (date picker) |
| **Checkbox** | *is checked*, *is not checked* |
| **Link (with target table)** | *contains* (searches linked display text), *is empty*, *is not empty* |

To filter a numeric or date range (for example, *between 10 and 50*), add two conditions on the same field using *greater than or equal* and *less than or equal*.

### Multi-Field Sorting

![Multi-Field Sort Dialog](docs/screenshots/13_sort_dialog.png)

Open **⋮ → Sort** to stack multiple sort rules by priority—each with **Ascending (↑)** or **Descending (↓)** direction. Duplicate fields are automatically ignored, and tapping **Default (creation order)** clears all sort rules.

---

## 7. Calculated Fields & Formula Engine

![Formula Editor Dialog](docs/screenshots/14_formula_editor.png)

Calculated fields compute values automatically from other fields in the same table. When adding or editing a calculated field, pick its **Result type** (*Text*, *Integer*, *Decimal*, or *Currency*) and enter your expression using `[Field Name]` references and the **Insert field…** button.

Tabula tracks field references internally by ID, so **renaming a field never breaks existing formulas**.

### Operators & Date Arithmetic

| Category | Syntax | Example | Notes |
|---|---|---|---|
| **Arithmetic** | `+`, `-`, `*`, `/`, `%`, `( )` | `([Quantity] * [Price]) % 100` | Division supports decimals. Dividing by `0` leaves the result empty. |
| **Text Concatenation** | `&` | `[First Name] & " " & [Last Name]` | Strings use `"double"` or `'single'` quotes. |
| **Date Arithmetic** | `[Date] + n`, `[Date] - n`, `[Date1] - [Date2]` | `[Due Date] - TODAY()` | Adding or subtracting numbers shifts the date by **whole days**. Subtracting two dates returns the difference in days. |
| **Comparisons** *(inside `IF`)* | `=`, `<>` / `!=`, `<`, `<=`, `>`, `>=` | `[Status] <> "Done"` | Combine conditions with `AND` / `OR`. |

### Functions Reference

Arguments may be separated by `,` or `;`. Function names are not case-sensitive.

| Function | Description | Example |
|---|---|---|
| `IF(condition, a, b)` | Returns `a` if `condition` is true, else `b`. Both branches must share the same type (text, number, or date). | `IF([Total] > 100 AND [VIP] = 1, [Total] * 0.9, [Total])` |
| `ROUND(x[, decimals])` | Rounds `x` to `decimals` places (optional). | `ROUND([Total] * 1.19, 2)` |
| `FLOOR(x)` | Rounds `x` down to the nearest whole number. | `FLOOR([Minutes] / 60)` |
| `ABS(x)` | Absolute value of `x`. | `ABS([Balance])` |
| `MIN(a, b, ...)` / `MAX(a, b, ...)` | Minimum / maximum across **2 or more** arguments of matching type. | `MAX([Q1], [Q2], [Q3])` |
| `LEN(text)` | Character length of `text`. | `LEN([Code])` |
| `UPPER(text)` / `LOWER(text)` | Converts `text` to upper or lower case. | `UPPER([Country])` |
| `TODAY()` | Current local date (today). | `TODAY() + 14` |
| `YEAR(date)` | Calendar year (e.g., `2026`). | `YEAR([Invoice Date])` |
| `MONTH(date)` | Month number (`1`–`12`). | `MONTH([Invoice Date])` |
| `DAY(date)` | **Day of month** (`1`–`31`). | `DAY([Invoice Date])` |
| `WDAY(date)` | **Day of week** (`0` = Sunday … `6` = Saturday, local time). | `WDAY([Work Date])` |
| `PREV(...)` | Value from the previous record (see below). | `[Odometer] - PREV([Odometer], [Date], 0)` |

### Sequential Tracking with PREV()

![PREV Formula Example](docs/screenshots/15_prev_formula.png)

`PREV()` retrieves a field's value from the immediately preceding record—ideal for mileage logs, fuel consumption, running deltas, and inventory tracking.

**Supported forms:**
- `PREV([Field])` — ordered by record creation order.
- `PREV([Field], [SortField])` — ordered by `[SortField]` ascending, with ties broken by creation order.
- `PREV([Field], DefaultValue)` — ordered by creation order, using `DefaultValue` when there is no preceding record.
- `PREV([Field], [SortField], DefaultValue)` — ordered by `[SortField]` ascending (then creation order), with `DefaultValue` for the first record.

**How `PREV()` behaves:**
- `PREV()` fields are **computed on the fly**: they cannot be used in filters or sorting, though column analytics reports (*Sum*, *Average*, *Min*, *Max*) work normally.
- Active **view filters** define which records are included when looking up the previous record *(the live search box text does not affect `PREV()` calculations)*.
- The `DefaultValue` must be a fixed value (not a field reference) matching the type of `[Field]`, and applies only when no preceding record exists (or when the sort field is empty).
- Sort fields used in `PREV()` are automatically indexed for smooth performance.

### Formula Rules & Limitations

- Calculated fields **cannot reference other calculated fields**.
- Calculated fields **cannot reference Link fields**.
- A field used inside a formula (including a `PREV()` sort field) cannot be deleted until the formula is updated or removed.
- Currency fields count in decimal currency units (e.g., `12.50` rather than `1250` cents). Empty numeric fields count as `0`; empty Date/Time values produce empty results where applicable.

---

## 8. CSV Import & Export Wizard

### Importing CSV into a New Table

![CSV Import Wizard](docs/screenshots/17_csv_wizard.png)

1. From the main **Tables** screen, tap **⋮ → Import CSV (new table)**.
2. Choose a `.csv` or `.txt` file using the Android file picker (no storage permission required).
3. **Automatic detection**:
   - **File size limit**: Up to **50 MB**.
   - **Encoding**: UTF-8 (with or without BOM), falling back to Windows-1252.
   - **Delimiter**: Auto-detects semicolon (`;`), comma (`,`), or tab (`\t`), with manual override.
   - **Type guessing**: Samples the first **200 rows** to suggest appropriate field types. (*Choice list* and *Link* are never guessed automatically, and values with leading zeros such as postal codes remain *Text*.)
4. Choose which columns to include, customize field names and types, enter a **New table name**, and tap **Import**.

### Importing CSV into an Existing Table

1. Open the target table and tap **⋮ → Import CSV**.
2. Confirm the delimiter and **First row is header** setting.
3. Map each CSV column to an existing table field (or leave as `— ignore —`). Header names are matched automatically (ignoring upper/lower case).
4. **Required fields**: Every required table field must be mapped before importing can begin.
5. **Flexible value parsing**: Accepts `yyyy-MM-dd`, `dd.MM.yyyy`, `d.M.yyyy`, `yyyy/MM/dd`, `dd/MM/yyyy`, decimal commas, thousands separators (`1.234,56`), currency symbols, and common Yes/No words (`1`, `true`, `ja`, `yes`, `wahr`, `x`, `✓`, `y`, `j` / `0`, `false`, `nein`, `no`, `falsch`, `n`).
6. **Link resolution**: Matches linked values against target display text (ignoring upper/lower case) or existing record IDs; unknown link values skip the row.
7. Invalid or skipped rows are summarized in the completion dialog (up to **10** detailed line messages). Calculated and coupled follower fields are skipped automatically.

### Key Field Checkbox & Duplicate Prevention

![CSV Key Field Duplicate Check](docs/screenshots/18_csv_key_fields.png)

When importing into an existing table, each mapped column displays a **Key field (duplicate check)** checkbox:

- **With Key Field(s) checked**: Select one or more columns as a unique key (e.g., *SKU*, *Customer ID*, or a combination like *First Name* + *Last Name*). Each incoming row is checked against both **existing records in the table** and **preceding rows in the same CSV file**. Matching rows are skipped without overwriting existing data and reported in the summary dialog.
- **With no Key Fields checked**: All valid CSV rows are imported as new records.

### CSV Export Options

![CSV Export Dialog](docs/screenshots/19_csv_export.png)

Open a table and tap **⋮ → Export CSV**:

- **Scope**:
  - **Whole table**: Exports all fields and all records in Table Designer order.
  - **Current view only**: Exports only matching records (search + filters), in active sort order, with only visible columns in their current display order. *(Automatically pre-selected whenever a search query or filter is active.)*
- **Delimiter**: Choose **Semicolon (Excel, German)**, **Comma**, or **Tab**.
- **Format**: UTF-8 with BOM and standard CRLF line endings for reliable Excel compatibility. Dates export as `yyyy-MM-dd`, times as `HH:mm`, decimals/currency with `.`, and checkboxes as `1`/`0`.

---

## 9. JSON Package Export & Import

While CSV handles flat rows, **JSON packages** preserve complete relational table designs—including field definitions, categories, formulas, master-follower links, saved views, linked target tables, and optional records—in a single portable `.json` file.

### Exporting a JSON Package

![JSON Export Dialog](docs/screenshots/20_json_export.png)

1. Long-press a table on the main screen and choose **JSON export …** (or open the table and tap **⋮ → JSON export …**).
2. Choose whether to check **Include table records**:
   - **Checked**: Exports table structure, categories, formulas, saved views, linked tables, **and** all records.
   - **Unchecked**: Exports a clean reusable database template without records.
3. **Automatic relational bundling**: Any target tables referenced by Link fields are included automatically in the same `.json` file.
4. Tabula opens the Android **Share** sheet so you can save the `.json` file locally or send it via email, messaging apps, or cloud storage.

### Importing a JSON Package

1. From either the main screen or inside a table, tap **⋮ → Import table from JSON …**.
2. Select a `.json` package file.
3. Tabula creates fresh unique internal IDs and reconnects all links, coupled follower fields, formulas, and saved views automatically—so imported tables never collide with or overwrite existing ones. A confirmation message reports how many tables were imported.

---

## 10. Database Backup & Restoration

![Restore Backup Confirmation Dialog](docs/screenshots/21_backup_restore.png)

Keep full snapshots of your entire Tabula database on your device or cloud drive:

- **Create backup**: From the main screen, tap **⋮ → Create backup** and pick a destination using the system file picker to save a complete `.db` backup file.
- **Restore backup**: From the main screen, tap **⋮ → Restore backup** and select a `.db` file.
- **Safety & Integrity Checks**: Before replacing your data, Tabula verifies the file format, checks that it is from a compatible app version, confirms all required tables exist, and runs a full integrity check. It also stores an **internal safety copy** first and restores your previous data automatically if anything goes wrong during the restore.
- Standard Android system backup is also supported.

---

## 11. Tips & Best Practices

1. **Group tables with categories** so large personal databases stay easy to browse.
2. **Use Link and coupled follower fields** instead of repeating names, addresses, or prices across tables.
3. **Share reusable templates with JSON** by unchecking *Include table records* during JSON export.
4. **Save frequent views** for recurring workflows (e.g., *Open Tasks*, *This Month's Mileage*, *Low Stock*).
5. **Preview filters before bulk deleting**: Check the matching records in the grid first, then use **Delete records… → Within Filter Range**.
6. **Back up before schema changes**: Create a `.db` backup before converting field types or running large CSV imports.

---

## 12. Supported Languages

Tabula is fully available in:

- **English**
- **German**

Both the interface and error messages follow your Android device language automatically.

---

## 13. Planned Improvements & Known Limitations

- Optional database encryption.
- Renaming saved views directly from the Views dialog.
- Setting default column widths directly in the Table Designer.
- Requires **Android 8.0 or newer**.

---

## 14. Feedback & Support

Found a typo in this manual, noticed a bug, or have a feature suggestion?

- Open an issue on [GitHub Issues](https://github.com/michaelcplusplus/tabula/issues).
- View the app listing on [Google Play](https://play.google.com/store/apps/details?id=de.mlauer.dbase).

---

## 15. License

The documentation in this repository is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.

---

*Tabula – Offline, relational, mobile database management simplified.*
