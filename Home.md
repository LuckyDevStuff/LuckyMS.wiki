# LuckyMS
### Welcome to the LuckyMS Wiki.

***

#### This page covers everything in the api. If you just want to get started go to the getstarted page.

1. MySQLService Object

* Create a connection to your mySQL service
```java
MySQLService service = new MySQLService("yourHostName", 3006, "username", password);
```

* Open the service connection
```java
service.connect();
```

* Close the server connection
```java
service.disconnect();
```

* Check if is connected
```java
service.isConnected();
```

* Create a database (Active ServiceConnection needed)
```java
service.createDatabase("name");
```

* Delete a Database (Active ServiceConnection needed)
```java
service.deleteDatabase("name");
```

* Connect into a database. (Active ServiceConnection not needed)
```java
MySQLDatabase database = service.connectToDB("name");
```

***

2. MySQLDatabase Object

* Close connection for database Object. (Active DatabaseConnection needed)
```java
database.disconnect();
```

* Open connection for database Object.
```java
database.connect();
```

* Get if DatabaseConnection is open.
```java
database.isConnected();
```

* Delete a table
```java
// Without errors ignored
database.deleteTable("name");
// With errors ignored
database.tryDeleteTable("name");
```

* Create table if not exists. (Active database connection needed)
```java
database.createTableIfNotExists("name", YourTableLayout.class);
```

***

3. TableLayout Class

* Create a new class called {tablename}TableLayout.class. There you can specify the table structure like following:

```java
@ColumnAttributes(ColumnType.VARCHAR, 16) 
Column name;
```
* Creates a column called "name" wich is type varchar(16) (Must always be used!)

```java
@NotNull 
@ColumnAttributes(ColumnType.VARCHAR, 16) 
Column name;
```
* Sets the column to not null. (Not compatible with @Null.)

```java
@Null
@ColumnAttributes(ColumnType.VARCHAR, 16) 
Column name;
```
* Sets the column to null. (Not compatible with @NotNull.)

```java
@PrimaryKey
@ColumnAttributes(ColumnType.VARCHAR, 16) 
Column name;
```
* Sets the column as a primary key.(Use only on one column.)

```java
@Comment("test")
@ColumnAttributes(ColumnType.VARCHAR, 16) Column name;
```
* Adds the comment "test" to the column. (Everywhere useable.)

***

4. MySQLTableObject (Active DatabaseConnection needed)

* Get table:
```java
MySQLTable table = database.getTable("name");
```

* Insert into table:
```java
table.insert("value1", "value2");
```

* Delete from table where is:
```java
table.deleteAllWhereIs("columnname", "value");
```

* Select \* from column:
```java
table.getContents("columnname");
```

Test if key exists in column:
```java
table.exists("columnname", "key");
```

* Update where is:
```java
table.updateWhereIs("columnupdate", "valueupdate", "columnwhere", "valueis");
```

* Get where is (use if you have set a primary key and/or want single results):
```java
{l|s|b|i}GetWhereIs("column", "wherekey", "isvalue");
```

* Get all where is (use if you havent set a primary key and expect to get multiple results):
```java
{l|s}GetAllWhereIs("column", "wherekey", "value")
```
