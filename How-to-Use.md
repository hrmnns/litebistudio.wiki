# How to Use LiteBI Studio

This guide explains the core features of LiteBI Studio and how to get the most out of your local BI platform.

## 📊 Managing Your Dashboard

The **Dashboard** is the first thing you see. It’s composed of "Widgets" (tiles) that display either system metrics or custom reports.

- **Add Widgets**: Click the **Add Widget** button to see a list of available system tiles (like Database Status, Clock, or Worklist).
- **Custom Reports**: Once you save a report in the **Query Builder**, it will appear here as a custom widget.
- **Rearrange**: Use drag-and-drop to organize your dashboard.
- **Presentation Mode**: Use the "Maximize" icon to enter a clean view for presentations.

## 📥 Importing Data (Excel)

LiteBI Studio makes it easy to bring your own data:

1.  Navigate to **Data Management** (Datasource) in the sidebar.
2.  In the **Data Import** tab, select **Smart Import**.
3.  Upload an Excel file (.xlsx).
4.  The system will analyze the sheets. You can choose which sheets to import and rename the target tables.
5.  Click **Start Import** – your data is now stored in the local SQLite database.

## 🔍 Exploring Data & Queries

### Data Inspector
The **Data Inspector** allows you to browse all tables. You can search, filter, and export results to Excel or PDF.

### Query Builder
The **Query Builder** is for advanced analysis:
- **Visual Builder**: Select tables and columns without writing code.
- **SQL Editor**: Write direct SQL queries for maximum power.
- **Save as Widget**: Save your results and visualizations (Bar, Line, Pie charts) to your dashboard.

## ⚙️ Settings & Security

- **Appearance**: Switch between Light, Dark, and System themes.
- **Security (PIN)**: Enable an optional App-PIN to lock the application on startup.
- **Language**: Switch between English and German.
- **Backup & Restore**: In **Data Management > Maintenance**, you can export your entire database as a backup file (optionally encrypted) or restore from a previous backup.

## 📌 The Worklist
While browsing data in the Inspector, you can add specific records to your **Worklist**. This is useful for marking records that need further review or manual processing.

*Need help? Check out the [GitHub Issues](https://github.com/hrmnns/litebistudio/issues) page.*
