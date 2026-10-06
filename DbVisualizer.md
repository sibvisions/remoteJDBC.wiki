This documentation describes how to configure DbVisualizer to connect to a database via a Remote JDBC server (middleware using HTTP/HTTPS) using the `remoteJDBC` driver.

---

## 1. Architecture Overview

* **Client:** DbVisualizer does not connect directly to standard database ports (such as TCP 1521 or 5432), but communicates via the HTTP/HTTPS protocol to a remote JDBC endpoint. Client requires `rjdbc-driver` and not the database specific driver.
* **Server / Middleware:** The application server receives the JDBC requests, forwards them to the actual target database, and returns metadata and query results to the client. Server requires `rjdb-server` and JDBC driver for used database system, e.g. Oracle JDBC driver.

---

## 2. Step-by-Step: Creating a Custom Driver in DbVisualizer

Since this is an HTTP-based custom driver, it must be added as a User Driver in DbVisualizer's Driver Manager:

1. **Open Driver Manager:** 
   Go to `Tools` -> `Driver Manager` in DbVisualizer.
2. **Create a New User Driver:**
   Click the **Create a new user driver** (plus icon) button in the toolbar.
3. Choose **Custom** template driver**
3. **Configure Driver Settings:**
   * **Name:** `Remote JDBC (HTTP)` (or a custom name of your choice)
   * **URL Format:** Enter the pattern for the connection URL, e.g., `jdbc:rjdbc:http://{host}:{port}/appname/jdbc/`
   * **Driver Class:** Automatically detected from library
4. **Driver artifacts and jar files**
   * Add an Artifact
   * Enter the Maven coordinates for the `remoteJDBC` driver:
     * **Group ID:** `com.sibvisions.rjdbc`
     * **Artifact ID:** `rjdbc-server`
     * **Version:** The desired version (refer to the [official GitHub repository of sibvisions/remoteJDBC](https://github.com/sibvisions/remoteJDBC))
     * Download dependencies

---

## 3. Setting Up the Connection

1. Open the Connection Wizard via `Database` -> `Create Database Connection` (or the plus icon in the Databases tab toolbar)
2. **Select the Driver:**
   * Choose your newly created `Remote JDBC (HTTP)` driver from the list
3. **Enter Connection Parameters:**
   * Set **Database Format** to e.g. Oracle
   * **Database URL:** Enter the URL pointing to the remote JDBC endpoint (e.g., `jdbc:rjdbc:http://localhost:8080/appname/jdbc/`)
   * **Database Userid/Password:** Enter your credentials required to authenticate against the database
   * **Enter driver properties** `Properties` -> `Connection Properties` -> `Driver Properties` -> `jdbcUrl` for the database behind application server (e.g. `jdbc:oracle:thin:@localhost:1521/XE`)
4. **Test and Connect:**
   * Click **Test Connection** to verify reachability over the HTTP/HTTPS channel.
   * Click **Connect** to establish the session and explore your schemas and database-specific views.