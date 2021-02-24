# LuckyMS Wiki
### Welcome to the LuckyMS wiki.

#### This page covers only the important things with examples to get started. If you want to learn it more advanced go to the home page.

1. Example in multiple lines:
* Connect to mysql create a table with to columns (name, age) and disconnect.

```java
MySQLService service = new MySQLService("host", 3006, "username", "password").connect();

// Create the database if not exists and connect to it.
MySQLDatabase testdb = service.createDBIfNotExists("testdb").connectToDB("testdb");

// Close the MySQLServiceConnection because we have got a Database connection
service.disconnect();

// We create a table with the given tablelayout class
testdb.createTableIfNotExists("testname", TestTableLayout.class);
```

2. Example in single line:
```java
// Everything executed in one single line
new MySQLService("host", 1000, "username", "password").connect().createDBIfNotExists("testdb").disconnect().connectToDB("testdb").createTableIfNotExists("testname", TestTableLayout.class)
```

TestTableLayout.java:
```java
public class TestTableLayout {

@PrimaryKey
@Comment("The name of the child")
@ColumnAttributes(ColumnType.VARCHAR, 16)
Column name;

@NotNull
@Comment("The age of the child")
@ColumnAttributes(ColumnType.INT)
Column age;

}
```