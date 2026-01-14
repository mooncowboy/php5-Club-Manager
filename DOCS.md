# Club Manager Modernization Documentation

## 1. Overall Architecture (Current Version)

The current application is a legacy PHP 5.6 web application built using a procedural programming style. It follows a "Page Controller" pattern where each PHP file represents a specific page or action (e.g., `add_member.php`, `login.php`).

### Key Components:
- **Presentation Layer**: Mixed HTML and PHP within the same files. Uses Bootstrap 3.3.7 for styling.
- **Logic Layer**: Business logic is scattered across page files, with common functions centralized in `funs.php`.
- **Data Access Layer**: Direct database interaction using the `mysqli` extension. Connection logic is in `dbconfig.php`.
- **Database**: MySQL database (defined in `Club-Manager-DB.sql`).

### Architecture Diagram

```mermaid
graph TD
    User["Web Browser"]
    
    subgraph "Application Server (Apache/PHP)"
        Index["index.php (Login)"]
        Home["home.php (Dashboard)"]
        Pages["Specific Pages<br/>(e.g., manage_members.php)"]
        
        Funcs["funs.php<br/>(Helper Functions)"]
        Config["dbconfig.php<br/>(DB Connection)"]
    end
    
    subgraph "Data Storage"
        DB[("MySQL Database")]
        FS["File System<br/>(imgs/ folder)"]
    end

    User --> Index
    User --> Home
    User --> Pages
    
    Index --> Funcs
    Home --> Funcs
    Pages --> Funcs
    
    Funcs --> Config
    Config --> DB
    
    Pages -.->|Uploads| FS
```

## 2. Running the Web Application

### PHP 5.6 (Legacy Mode)
To run the current version, you need a legacy AMP stack:
1.  **Environment**: XAMPP/WAMP targeting PHP 5.6 or a Docker container `php:5.6-apache`.
2.  **Database**: MySQL 5.6 or 5.7.
3.  **Setup**:
    *   Import `Club-Manager-DB.sql` into your MySQL server.
    *   Edit `dbconfig.php` to match your MySQL credentials (`$hostname`, `$user`, `$password`, `$dbname`).
    *   Place source code in the web root.
    *   Access via `http://localhost/`.

### PHP 8.5 (Modernized Goal)
To run the modernized version (once formatting updates are applied):
1.  **Environment**: Docker is highly recommended to ensure consistency.
2.  **Container**: `php:8.5-apache` (or `php:8.4-apache` as 8.5 is future-facing).
3.  **Extensions**: Ensure `pdo` and `pdo_sqlite` (or `pdo_mysql`) are enabled.
4.  **Setup**:
    *   Use `docker-compose up` (to be created).
    *   Environment variables should replace hardcoded credentials.

## 3. Test Coverage

**Current Status: 0%**
- There are no automated tests (Unit, Integration, or E2E) present in the codebase.
- No `tests/` directory or `phpunit.xml` configuration exists.
- **Risk**: Any change during modernization has a high risk of breaking functionality without manual regression testing.

## 4. Cloud Readiness for PaaS

The application currently violates several factors of independent, scalable cloud deployment (12-Factor App methodology):

- **Stateful File System**: User uploads (profile pictures) are stored in the local `imgs/` directory. This will break on ephemeral instances (Heroku, Azure App Service, AWS Elastic Beanstalk) unless persistent storage or Blob storage (S3/Azure Storage) is implemented.
- **Configuration**: Database credentials are hardcoded in `dbconfig.php`. They must be moved to Environment Variables.
- **Dependencies**: No `composer.json` file. dependencies are manually vendored (JS/CSS files).
- **Session Handling**: Uses default PHP file-based sessions. For scalability, a distributed session store (Redis/Memcached) is needed.

## 5. Database Requirements & SQLite Migration

### Current Database (MySQL)
- **Engine**: InnoDB / MyISAM.
- **Schema**: 5 Tables (`userinfo`, `blog_posts`, `notice`, `sessions`, `attendance`).
- **Data Types**: `int(5)`, `varchar`, `text`, `datetime`, `timestamp`.

### Changes Needed for SQLite (Portable DB)
1.  **Connection Logic**: Replace `mysqli` connection in `dbconfig.php` with `PDO` using the SQLite driver.
2.  **Schema Adaptation**:
    *   `AUTO_INCREMENT` → `AUTOINCREMENT`.
    *   `int(5)` → `INTEGER`.
    *   `timestamp` with `ON UPDATE` triggers → SQLite requires triggers or application-level timestamp handling.
    *   Date/Time types → SQLite stores these as `TEXT` or `INTEGER` (Unix Epoch).
3.  **Query Adaptation**:
    *   Replace `mysqli_*` functions with `PDO` methods.
    *   Ensure SQL syntax is compatible (e.g., escaping, string concatenation).

## 6. Migration Strategy

1.  **Containerization**: Create a `Dockerfile` and `docker-compose.yml` to stabilize the dev environment.
2.  **Dependency Management**: Initialize `composer.json` to manage PHP version and future libraries.
3.  **Database Abstraction Layer (DAL)**: 
    *   Refactor `dbconfig.php` to use `PDO`.
    *   Create a wrapper class or service in `funs.php` to handle queries, replacing raw `mysqli_query` calls.
4.  **Security Hardening**:
    *   **CRITICAL**: Replace string concatenation in SQL queries with **Prepared Statements** to prevent SQL Injection.
    *   Hash passwords (currently plaintext) using `password_hash()` and `password_verify()`.
5.  **Code Modernization**:
    *   Add type hinting to functions in `funs.php`.
    *   Replace deprecated functions (`stripslashes` usage check, etc.).
    *   Fix undefined variable warnings (PHP 8 is stricter).
6.  **Testing**: Write basic smoke tests (HTTP status checks) to verify pages load.

## 7. Potential Issues & Breaking Changes

- **SQL Injection**: The `login()` function and others use direct variable interpolation (`$username = $_POST['username']... "SELECT ... where username ='$username'"`). This is a severe security vulnerability.
- **Password Security**: Passwords appear to be stored in plain text or simple encoding. This needs immediate remediation.
- **Serialized Data**: The `attendance` table uses `serialize()`/`unserialize()`. This is a security risk if input isn't sanitized and creates tight coupling to PHP internals. Migration might require data transformation.
- **Global Variables**: Heavy reliance on `global $con;` makes functions hard to test and maintain.
- **PHP 8 Compatibility**:
    *   Handling of `null` values in internal functions.
    *   Stricter error reporting (Warnings became Errors).
