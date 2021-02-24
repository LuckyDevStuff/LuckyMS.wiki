# LuckyMS
### Welcome to the LuckyMS Wiki.

***

#### This page covers everything for the api. If you just want to get started go to the getstarted page.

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

* Create Table if not exists. (Active database connection needed)

You first need to create a class where you define the layout. As example, TestTableLayout.java.

In there you can use following statements:

```java
@ColumnAttributes(ColumnType.VARCHAR, 16) Column name;
```
Creates a column called "name" wich is type varchar(16)

The ... stands for the column declaration.

```java
@NotNull ...
```
Sets the column to not null.

```java
@Null ...
```
Sets the column to null.

`@PrimaryKey ...`
Sets the column as a primary key.

`@Comment("test") ...`
Adds the comment "test" to the column.

Parse a layout and create a table with it by using:
`database.createTableIfNotExist("name", TestTableLayout.class);`

Delete Table by using:
`database.tryDeleteTable("name");`

4. Tables (Active DatabaseConnection needed)

Get table:
`MySQLTable table = database.getTable("name");`

Insert into table:
`table.insert("column1", "column2");`

Delete from table where is:
`table.deleteAllWhereIs("columnname", "value");`

Select * from column:
`table.getContents("columnname");`

Test if key exists in column:
`table.exists("columnname", "key");`

Update where is:
`table.updateWhereIs("columnupdate", "valueupdate", "columnwhere", "valueis");`

Get where is (use if you have set a primary key and/or want single results):
`{l|s|b|i}GetWhereIs("column", "wherekey", "isvalue");`

Get all where is (use if you havent set a primary key and expect to get multiple results):
`{l|s}GetAllWhereIs("column", "wherekey", "value")`

### That was all.
