# Data Import & Schema

LiteBI Studio is designed to make data ingestion seamless. This page explains how the "Smart Import" works and how your data is structured within the local database.

## 📥 Smart Import Engine

The Smart Import feature is the core of LiteBI Studio's data flexibility. It allows users to turn flat Excel files into structured database tables without manual configuration.

### How it works:
1.  **File Analysis**: When a `.xlsx` file is uploaded, the engine scans all available worksheets.
2.  **Header Detection**: It automatically identifies the first row as headers.
3.  **Type Mapping**: The system analyzes the data rows to determine the appropriate SQLite data types (TEXT, INTEGER, REAL, etc.) for each column.
4.  **Collision Handling**: If a table with the same name already exists, you can choose to overwrite it or rename the incoming data.

## 🏗️ Internal Database Schema

LiteBI Studio uses **SQLite WASM** for storage. Your data is organized into three main categories of tables:

### 1. User Data Tables
These are the tables created during the import process. They contain your raw business data.
- **Naming**: Usually named after the Excel sheet (e.g., `Sales_2024`).
- **Storage**: Stored as standard SQLite tables, searchable and queryable via SQL.

### 2. System Tables
LiteBI Studio maintains several internal tables to manage the application state:
- `_system_widgets`: Stores your dashboard configuration.
- `_system_queries`: Contains saved SQL queries and visualization settings.
- `_system_worklist`: Keeps track of items added to your manual worklist.

### 3. Metadata & Logs
- The system keeps a small metadata registry to track when tables were last updated or imported.

## 🛠️ Schema Management

Since LiteBI Studio is a local-first application, you have full control over the schema:

- **Adding Columns**: Currently, the easiest way to "update" a schema is to re-import the Excel sheet with the new columns.
- **Data Integrity**: The system performs basic validation during import to ensure that date formats and numbers match the detected column types.
- **Primary Keys**: By default, imports create a hidden row-ID column to ensure every record is uniquely addressable within the application (especially for the Worklist feature).

## 💡 Best Practices for Excel Files

To ensure the best import results:
- **Clean Headers**: Use clear, unique names in the first row. Avoid special characters.
- **No Empty Sheets**: Remove empty sheets from your workbook before uploading.
- **Consistent Data**: Ensure that columns meant for numbers don't contain stray text values.

---

*For technical details on how to query these tables, visit the [Developer Guide](Developer-Guide).*
