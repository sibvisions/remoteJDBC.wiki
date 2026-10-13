We have tested different Java tools with remoteJDBC driver.

[DBeaver (Community Edition)](https://dbeaver.com/)<br/>
[DbVisualizer](https://www.dbvis.com/)<br/>
[SQuirreL SQL](https://squirrel-sql.sourceforge.io/)<br/>
[SQL Workbench/J](https://www.sql-workbench.eu/)<br/>
[DataGrip (Trial)](https://www.jetbrains.com/datagrip/)<br/>
[RazorSQL (Trial)](https://razorsql.com/)<br/>

The configuration is similar for all tools. Set up a new driver (rjdbc.jar, jvxserialize.jar) and then set up a new connection. That's pretty much it. <br/>
We didn't have any problems with above tools but RazorSQL was special because bundled JVM didn't include ```java.net.http.HttpClient```.

Start RazorSQL with a custom Java version, e.g. under macOS

```java -jar /Applications/RazorSQL.app/Contents/Java/razorsql.jar -jar```

To see debug output in DBeaver, start binary from command line, e.g. under macOS

```/Applications/DBeaver.app/Contents/MacOS/dbeaver```
