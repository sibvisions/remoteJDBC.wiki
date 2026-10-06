This documentation describes how to configure DBeaver to connect to a database via a Remote JDBC server (middleware using HTTP/HTTPS), using the `remoteJDBC` driver.

---

## 1. Architecture Overview

* **Client:** DBeaver does not connect directly to standard database ports (such as TCP 1521 or 5432), but communicates via the HTTP/HTTPS protocol to a remote JDBC endpoint. Client requires `rjdbc-driver` and not the database specific driver.
* **Server / Middleware:** The application server receives the JDBC requests, forwards them to the actual target database, and returns metadata and query results to the client. Server requires `rjdb-server` and JDBC driver for used database system, e.g. Oracle JDBC driver.

---

## 2. Creating the Driver

Since this is a custom HTTP-based driver, it must be set up as a user-defined driver in the Driver Manager. The specific **driver type** must be defined during this creation process:

1. **Open Driver Manager:** 
   Go to `Database` -> `Driver Manager` in DBeaver.
2. **Create a New Driver:**
   Click **New** and fill in the parameters:
   * **Driver Name:** `Remote JDBC (HTTP)` (or a custom name of your choice)
   * **Class Name (Driver Class):** `com.sibvisions.rjdbc.RemoteDriver`
   * **Driver Type:** Although the connection is tunneled over HTTP, `remoteJDBC` fully supports the transmission of database-specific metadata. By choosing or matching the appropriate driver type configuration for your target database, DBeaver will display not only generic views but also **database-specific views**, system catalogs, and vendor-specific functions (e.g., for Oracle, PostgreSQL, etc.) in the object navigator.
   * **URL Template:** Matches the driver's schema, e.g., `jdbc:rjdbc:http://{host}:{port}/appname/jdbc/`
   * **Standard Port:** The port of the application server (e.g., `80`, `443`, or a custom port like `8080`)
3. **Add Maven Artifact:**
   * Switch to the **Libraries** tab
   * Click **Add Artifact**
   * Enter the Maven coordinates for the `remoteJDBC` driver:
     * **Group ID:** `com.sibvisions.rjdbc`
     * **Artifact ID:** `rjdbc-driver`
     * **Version:** The desired version (refer to the [remoteJDBC](https://github.com/sibvisions/remoteJDBC))
   * Click **Download/Update** to let DBeaver automatically fetch the artifact and its dependencies
   * Confirm with **OK**

---

## 3. New Connection

1. Launch the connection wizard via **New Database Connection** and select your newly created custom driver.
2. **Enter Connection Parameters:**
   * **Host** Enter the hostname.   
   * **Port** Enter the port.
   * **Database** Enter the database name.
   * **Credentials:** Enter the username and password required to access the middleware service or database.
3. **Enter driver properties**
   * Enter `jdbcUrl` for the database behind application server (e.g. `jdbc:oracle:thin:@localhost:1521/XE`)
3. **Test and Finish:**
   * Click **Test Connection** to verify reachability over the HTTP/HTTPS channel and complete the wizard.