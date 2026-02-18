# Welcome to LiteBI Studio

**LiteBI Studio** is a lightweight, browser-based Business Intelligence (BI) and analytics platform. Designed with privacy and performance in mind, it allows you to analyze, visualize, and manage your data directly in your browser without ever sending it to a server.


## 🚀 Key Features

- **Privacy First**: All data is stored and processed locally in your browser. No server-side storage, no cloud-dependency.
- **SQLite Power**: Uses **SQLite WASM** technology for high-performance database operations directly in the browser tab.
- **Smart Import**: Analyze and import Excel files effortlessly. The system automatically detects structures and creates matching tables.
- **Advanced Querying**: Build complex SQL queries or use the visual builder to create meaningful reports.
- **Custom Dashboards**: Organize your reports and system metrics into personalized dashboards.
- **Offline Ready**: Once loaded, LiteBI Studio works completely offline.
- **Local Security**: Protect your data with an optional App-PIN.

## 🛠️ Technology Stack

LiteBI Studio is built using a modern, efficient stack:

*   **Frontend**: React 19 + TypeScript
*   **Database**: SQLite (via `@sqlite.org/sqlite-wasm`)
*   **Styling**: Tailwind CSS
*   **Icons**: Lucide React
*   **Build Tool**: Vite
*   **State & Drag-Drop**: `@dnd-kit`

## 🏁 Quick Start

To get started with development locally:

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/hrmnns/litebistudio.git
    cd litebistudio
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

3.  **Run the development server**:
    ```bash
    npm run dev
    ```

4.  **Build for production**:
    ```bash
    npm run build
    ```

## 📖 Documentation Sections

*   [How to Use](How-to-Use) (Coming soon)
*   [Data Import & Schema](Data-Import-&-Schema) (Coming soon)
*   [Database Maintenance](Database-Maintenance) (Coming soon)
*   [Developer Guide](Developer-Guide) (Coming soon)

*© 2026 cherware.de, LiteBI Studio Project. Released under the MIT License.*
