This documentation provides comprehensive guides on how to set up and use **Remote JDBC** via HTTP/HTTPS using the `remoteJDBC` driver. 

Remote JDBC enables secure database access over standard web protocols (HTTP/HTTPS), eliminating the need for direct, exposed database ports or complex VPN infrastructures.

---

## 🚀 Core Features

* **HTTP/HTTPS Tunneling:** Route all JDBC traffic—including prepared statements, transactions, and metadata—safely through standard web servers or application server endpoints.
* **Database-Specific Views & Metadata:** Unlike generic drivers that only provide basic catalogs, `remoteJDBC` fully supports transmitting database-specific metadata. This ensures that vendor-specific views, system catalogs, and advanced functions (e.g., for Oracle, PostgreSQL, etc.) are fully available in your database clients.
* **No Direct DB Access Required:** Protect your database infrastructure by keeping direct database ports closed on firewalls; all communication is channeled securely through the middleware application server.

---

## 📚 Client Configuration Guides

Choose your preferred database client below for step-by-step setup instructions, including driver creation via Maven artifacts:

* **[DBeaver Configuration](./DBeaver-Configuration)** – Step-by-step guide for setting up `remoteJDBC` in DBeaver.
* **[DbVisualizer Configuration](./DbVisualizer-Configuration)** – Step-by-step guide for setting up `remoteJDBC` in DbVisualizer.

---

## 🛠️ Quick Maven Reference

To integrate the driver into your clients or applications, use the official Maven coordinates:

```
<dependency>
    <groupId>com.sibvisions.rjdbc</groupId>
    <artifactId>rjdbc-driver</artifactId>
    <version>1.12</version>
</dependency>
```

For further technical details, source code, and updates, visit the [official GitHub repository of remoteJDBC](https://github.com/sibvisions/remoteJDBC).

For the server-side use: 

```
<dependency>
    <groupId>com.sibvisions.rjdbc</groupId>
    <artifactId>rjdbc-server-javax</artifactId>
    <version>1.12</version>
</dependency>
```

or 

```
<dependency>
    <groupId>com.sibvisions.rjdbc</groupId>
    <artifactId>rjdbc-server-jakarta</artifactId>
    <version>1.12</version>
</dependency>
```