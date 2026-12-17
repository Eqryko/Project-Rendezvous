# 🚀 Project Rendezvous — Archive System v2.0

**Project Rendezvous** is a dynamic web application for managing and browsing an astronautics archive. The system lets users explore data on missions, astronauts, companies, and launch vehicles through a smooth, modern, and responsive interface.

---

## 🛠️ Tech Stack

The project is built using industry-standard technologies to ensure performance, scalability, and security:

- **Frontend:** HTML5, CSS3 (Custom Animations), JavaScript (ES6+).
- **Backend:** PHP 8.x.
- **Database:** MySQL / MariaDB.
- **Communication:** AJAX via the **Fetch API** with asynchronous handling (**Promises**).
- **Security:** Prepared Statements with **PDO** (PHP Data Objects).

---

## ✨ Key Features

### 🔍 Explore Mode (AJAX Search)
The archive uses **AJAX** to filter results in real time. Powered by the **Fetch API**, users can type search terms and see the table update instantaneously without reloading the page.
- **Smart Filtering:** The system automatically detects categories (e.g., "Mission", "Astronaut") within the search query via server-side parsing.
- **Smooth UI:** CSS animations coordinated with JavaScript-driven DOM injection.

### 🔐 Authentication & Session System
- Granular user session management (`session_start`).
- Protection of restricted areas (e.g., `profilo.php`, `crea_voce.php`).
- **Data Integrity:** Fresh data is fetched from the database on every page load to prevent inconsistencies between the session and the DB.

### 🗄️ Database Architecture
The `astronauticadb` database implements standard relational patterns:
- **1:N:** Between categories and entries.
- **N:M:** Handled via join tables (e.g., Astronauts <-> Missions).
- **Constraints:** Use of Foreign Keys and `UNIQUE` indexes to enforce relationship cardinality (especially for 1:1 relationships).

---

## 📂 Project Structure

```text
/Project-Rendezvous
├── /assets
│   ├── /fonts
│   ├── /images
│   ├── /styles        # Stylesheets (rstyle.css, nav_style.css)
│   └── /scripts       # JS logic (exploreScript.js, animations)
├── /src
│   ├── /services
│   └── /components    # Core (config.php with PDO connection)
├── /auth              # Login and Registration modules
├── /infos
├── ricerca.php        # Main page with Dual-Mode logic (HTML/AJAX)
├── profilo.php        # User dashboard and session control
└── voce.php           # Detailed view of a single entry
```
