Since LiteBI Studio is a local-first application, you are the owner of your data. This page describes how to keep your local database healthy, secure, and backed up.

## 💾 Backup & Restore

Your data is stored in your browser's internal storage. To prevent data loss (e.g., when clearing browser cache or switching devices), regular backups are essential.

### Creating a Backup
1.  Navigate to **Data Management > Maintenance**.
2.  Click **Export Database**.
3.  Choose a location on your computer to save the `.sqlite` (or custom encrypted format) file.
4.  **Note**: This file contains all your imported data, saved queries, and dashboard settings.

### Restoring from Backup
1.  Navigate to **Data Management > Maintenance**.
2.  Click **Restore Database**.
3.  Select your previously exported backup file.
4.  **Warning**: Restoring a database will overwrite your current local data. Ensure you have a backup of your current state if needed.

## 🧹 Optimization (VACUUM)

As you import and delete data, the database file can become fragmented or larger than necessary.

- **What it does**: The **Optimize (Vacuum)** command rebuilds the database file, reclaiming unused space and potentially improving query performance.
- **When to use**: Run this after deleting large amounts of data or after multiple heavy imports.
- **How to run**: Found under **Data Management > Maintenance**.

## 🗑️ Managing Data Volume

If LiteBI Studio feels sluggish or you are running low on browser storage:

1.  **Delete Unused Tables**: Use the **Data Inspector** to identify and delete tables you no longer need.
2.  **Clear All Data**: In the Maintenance section, there is an option to **Factory Reset (Clear All Data)**. This will wipe the local database and reset the application to its initial state.
3.  **Check Storage**: Browsers have different storage limits for local data (indexedDB). Ensure you monitor your data volume if you import very large datasets (millions of rows).

## 🔒 Security Maintenance

- **PIN Management**: You can change your App-PIN at any time in the **Security** settings.
- **Encrypted Backups**: If you use an App-PIN, your backups can be optionally encrypted with a key derived from your PIN. Keep your PIN safe, as backups cannot be restored without it if encryption was enabled.

---

*For more information on the internal storage structure, see [Data Import & Schema](Data-Import-&-Schema).*
