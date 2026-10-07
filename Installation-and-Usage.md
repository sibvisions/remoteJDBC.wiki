This page describes how to use the Remote JDBC server JARs and how to deploy them in a servlet container such as Apache Tomcat.

Remote JDBC consists of two parts:

- Remote JDBC Driver: Used by the client application, for example DBeaver or a Java application.
- Remote JDBC Server: Runs on the server and provides the remote JDBC endpoint.

The database-specific JDBC driver is installed on the server. It is not required on the client.

## Server JARs

Remote JDBC provides server JARs for the two Servlet API variants:

- `rjdbc-server-javax` for applications using the `javax.servlet` API
- `rjdbc-server-jakarta` for applications using the `jakarta.servlet` API

Use the server JAR that matches the Servlet API of the servlet container.

For example:

- Tomcat 9 uses the `javax.servlet` API and therefore requires `rjdbc-server-javax`.
- Tomcat 10 and newer use the `jakarta.servlet` API and therefore require `rjdbc-server-jakarta`.

Do not use both variants in the same web application.

## Server JAR Dependencies

The Remote JDBC server requires the Remote JDBC server JAR and its runtime dependencies.

The JDBC driver of the target database must also be available to the server.

For example, when connecting to Oracle, the Oracle JDBC driver must be installed on the server.

The client does not need the Oracle JDBC driver.

## Deploying the Server in Tomcat

The Remote JDBC server is deployed as a normal web application.

A typical Tomcat deployment looks like this:

```text
apache-tomcat/
  |
  +-- webapps/
       |
       +-- myapp/
            |
            +-- WEB-INF/
                 |
                 +-- web.xml
                 |
                 +-- lib/
                      |
                      +-- rjdbc-server-javax-<version>.jar
                      +-- jvxserialize-<version>.jar
                      +-- <database-jdbc-driver>.jar
```

The database JDBC driver must be visible to the Remote JDBC server class loader.

The remote JDBC server can be bundled with your existing web application as well.


## Servlet Configuration

The Remote JDBC server is provided by the `JdbcServlet`.

A basic servlet configuration looks like this:

```xml
<servlet>
    <servlet-name>rjdbc</servlet-name>
    <servlet-class>com.sibvisions.rjdbc.server.JdbcServlet</servlet-class>
</servlet>

<servlet-mapping>
    <servlet-name>rjdbc</servlet-name>
    <url-pattern>/jdbc/*</url-pattern>
</servlet-mapping>
```

The resulting endpoint depends on the Tomcat context path and servlet mapping.

For example:

```text
http://localhost:8080/myapp/jdbc
```

or:

```text
https://server.example/myapp/jdbc
```

## Development / Test Environment

The development environment is intended for development, testing and integration tests.

In this mode, the target JDBC URL can be supplied by the client.

Because the client can select the target JDBC URL, the server should restrict which URLs are allowed.

For example:

```xml
<init-param>
    <param-name>environment</param-name>
    <param-value>development</param-value>
</init-param>

<init-param>
    <param-name>allowedJdbcUrls</param-name>
    <param-value>
        jdbc:oracle:thin:@localhost:1521/XE
    </param-value>
</init-param>
```

The `allowedJdbcUrls` parameter defines which JDBC URLs may be used by clients.

Multiple URLs can be specified.

Wildcards can be used where supported by the Remote JDBC configuration.

For example:

```xml
<init-param>
    <param-name>environment</param-name>
    <param-value>development</param-value>
</init-param>

<init-param>
    <param-name>allowedJdbcUrls</param-name>
    <param-value>jdbc:oracle:thin:@localhost:1521/XE,jdbc:postgresql://localhost:5432/*</param-value>
</init-param>
```

This configuration is useful when developers or test environments need to connect to different databases through the same Remote JDBC server.

The important characteristic of development mode is:

```text
Client
  |
  | Remote JDBC
  | + target JDBC URL
  v
Remote JDBC Server
  |
  | JDBC
  v
Database
```

The server therefore uses the JDBC URL supplied by the client, provided that the URL is allowed.

An unrestricted configuration such as:

```xml
<init-param>
    <param-name>allowedJdbcUrls</param-name>
    <param-value>*</param-value>
</init-param>
```

should only be used in a controlled development or test environment.

It should not be used for a publicly accessible production server.

## Production Environment

Production mode is intended for real deployments.

In production mode, the database connection is configured on the server.

The client does not select the database.

A typical configuration contains:

```xml
<init-param>
    <param-name>environment</param-name>
    <param-value>production</param-value>
</init-param>

<init-param>
    <param-name>jdbcUrl</param-name>
    <param-value>jdbc:oracle:thin:@dbserver:1521/ORCL</param-value>
</init-param>

<init-param>
    <param-name>jdbcUsername</param-name>
    <param-value>application_user</param-value>
</init-param>

<init-param>
    <param-name>jdbcPassword</param-name>
    <param-value>change-me</param-value>
</init-param>
```

The architecture is therefore:

```text
Client
  |
  | Remote JDBC
  v
Remote JDBC Server
  |
  | configured JDBC URL
  | configured username/password
  v
Database
```

The database connection information remains on the server.

This is the main difference between development/test and production.

## Development vs. Production

Development/test:

- The client can specify the target JDBC URL
- The server restricts the permitted URLs using `allowedJdbcUrls`
- Different databases can be used through the same Remote JDBC server
- This mode is useful for development and testing

Production:

- The JDBC URL is configured on the server
- The database username is configured on the server
- The database password is configured on the server
- The client cannot select another database
- The server controls which database is accessed
- Authentication must be configured
- HTTPS should be used for the connection

In short:

Development/Test:

Client -> JDBC URL -> Remote JDBC Server -> Database

Production:

Client -> Remote JDBC Server -> configured Database

## Production Authentication

A production server requires authentication.

A token must be configured on the server:

```xml
<init-param>
    <param-name>token</param-name>
    <param-value>use-a-strong-random-token</param-value>
</init-param>
```

The client then supplies the corresponding token as a connection property.

A custom token manager can also be configured if required.

```xml
<init-param>
    <param-name>tokenManager</param-name>
    <param-value>com.example.CustomTokenManager</param-value>
</init-param>
```

The token authenticates the Remote JDBC connection.

It does not encrypt the network connection.

For production deployments, use HTTPS.

## HTTPS

Remote JDBC communicates using HTTP or HTTPS.

For production deployments, HTTPS is recommended:

```text
Client
  |
  | HTTPS
  v
Tomcat / Reverse Proxy
  |
  | Remote JDBC
  v
Database
```

HTTPS protects the HTTP connection and therefore also protects the Remote JDBC communication and authentication information during transport.

TLS can either be terminated directly by Tomcat or by a reverse proxy in front of Tomcat.

## Protocol Encryption

Remote JDBC can additionally encrypt protocol data using a PKCS#12 private key.

For example:

```xml
<init-param>
    <param-name>privateKey</param-name>
    <param-value>rjdbc-appserver.p12</param-value>
</init-param>

<init-param>
    <param-name>privateKeyPassword</param-name>
    <param-value>...</param-value>
</init-param>

<init-param>
    <param-name>privateKeyAlias</param-name>
    <param-value>rjdbc</param-value>
</init-param>
```

This is independent of HTTPS.

HTTPS protects the network transport.

Remote JDBC protocol encryption additionally protects the protocol payload.

For most production deployments, HTTPS together with authentication and a fixed server-side database configuration provides the required setup.

## Database JDBC Driver

The JDBC driver for the target database must be installed on the Remote JDBC server.

For Oracle, for example:

```java
oracle.jdbc.OracleDriver
```

with a JDBC URL such as:

```java
jdbc:oracle:thin:@dbserver:1521/ORCL
```

For PostgreSQL:

```java
org.postgresql.Driver
```

with a JDBC URL such as:

```java
jdbc:postgresql://dbserver:5432/database
```

The database must be reachable from the server running Remote JDBC.

The client only needs network access to the Remote JDBC HTTP/HTTPS endpoint.

## Client Connection

The client uses the Remote JDBC driver.

The JDBC URL points to the Remote JDBC server:

```java
jdbc:rjdbc:https://server.example/rjdbc/jdbc
```

The database JDBC URL is not appended to the Remote JDBC HTTP URL.

In production, the target JDBC URL is configured on the server.

In development/test mode, the target JDBC URL can be supplied by the client if it is permitted by `allowedJdbcUrls`.

For example, this is the Remote JDBC endpoint:

```java
jdbc:rjdbc:https://server.example/rjdbc/jdbc
```

It is not the target database URL:

```java
jdbc:oracle:thin:@localhost:1521/XE
```

The Oracle URL belongs to the Remote JDBC server configuration in production mode.

## Idle Timeout

Remote JDBC maintains server-side sessions for remote JDBC connections.

The idle timeout can be configured with:

```xml
<init-param>
    <param-name>idleTimeout</param-name>
    <param-value>1800000</param-value>
</init-param>
```

The value is specified in milliseconds.

For example:

```text
1800000 ms = 30 minutes
```

An idle timeout of `0` disables the idle timeout.

## CLOB Prefetch

CLOB prefetching can be configured with:

```xml
<init-param>
    <param-name>clobPrefetchSize</param-name>
    <param-value>102400</param-value>
</init-param>
```

The value is specified in characters, not megabytes.

For example:

```text
102400 = 102,400 characters
```

The setting controls how much CLOB data is prefetched before additional data has to be requested.

## Troubleshooting

### No suitable driver

If the client reports:

```text
No suitable driver
```

check that the client is using the Remote JDBC driver and a Remote JDBC URL.

Correct:

```text
jdbc:rjdbc:https://server.example/rjdbc/jdbc
```

Incorrect:

```text
jdbc:oracle:thin:@localhost:1521/XE
```

The Oracle JDBC URL is the target database URL and is not the Remote JDBC client URL.

### Database Driver Not Found

If the Remote JDBC server cannot find the database driver, verify that:

- The database JDBC JAR is installed on the server.
- The JAR is visible to the Remote JDBC server class loader.
- The JDBC URL uses the correct database-specific prefix.
- The corresponding JDBC driver class is available.

For Oracle, for example:

```java
oracle.jdbc.OracleDriver
```

For PostgreSQL:

```java
org.postgresql.Driver
```

### Production Connection Problems

For a production configuration, verify that the server has the required settings:

```text
environment=production
jdbcUrl=<server-side JDBC URL>
jdbcUsername=<server-side database user>
jdbcPassword=<server-side database password>
token=<authentication token>

or:

tokenManager=<token manager class>
```

The client must connect to the Remote JDBC endpoint and provide the configured authentication information.

## Example Production Configuration

A complete production servlet configuration can look like this:

```xml
<servlet>
    <servlet-name>RemoteJDBCServlet</servlet-name>
    <servlet-class>com.sibvisions.rjdbc.server.JdbcServlet</servlet-class>

    <init-param>
        <param-name>environment</param-name>
        <param-value>production</param-value>
    </init-param>

    <init-param>
        <param-name>jdbcUrl</param-name>
        <param-value>jdbc:oracle:thin:@dbserver:1521/ORCL</param-value>
    </init-param>

    <init-param>
        <param-name>jdbcUsername</param-name>
        <param-value>application_user</param-value>
    </init-param>

    <init-param>
        <param-name>jdbcPassword</param-name>
        <param-value>change-me</param-value>
    </init-param>

    <init-param>
        <param-name>token</param-name>
        <param-value>use-a-long-random-token</param-value>
    </init-param>

</servlet>

<servlet-mapping>
    <servlet-name>RemoteJDBCServlet</servlet-name>
    <url-pattern>/jdbc/*</url-pattern>
</servlet-mapping>
```

Do not store real database passwords or authentication tokens in source control.

## Recommended Production Architecture

A typical production deployment looks like this:

```text
+------------------+           +---------------------+
| JDBC Client      |---------->| Tomcat              |
|                  |  (HTTPS)  |                     |
| DBeaver          |           | Remote JDBC Server  |
| Java Application |           | JdbcServlet         |
+------------------+           +----------+----------+
                                          |
                                          | JDBC
                                          |
                                          v
                                 +-----------------+
                                 | Database        |
                                 | Oracle          |
                                 | PostgreSQL      |
                                 | MySQL           |
                                 | ...             |
                                 +-----------------+
```

The database JDBC driver and database credentials remain on the server.

The client only needs the Remote JDBC driver and access to the Remote JDBC HTTP/HTTPS endpoint.