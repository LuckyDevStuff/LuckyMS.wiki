# LuckyMS Wiki
### Welcome to the LuckyMS wiki.

#### This page covers only the important things with examples to get started. If you want to learn it more advanced go to the home page.

Example1 in multiple lines:
#### Connect to mysql create a table with to columns (name, age) and disconnect.
`java
// Connect to mysql server
MySQLService service = new MySQLService("host", 3006, "username", "password").connect();

// Create the database if not exists and connect to it.
MySQLDatabase testdb = service.createDBIfNotExists("testdb").connectToDB("testdb");

// Close the MySQLServiceConnection because we have got a Database connection
service.disconnect();

// We create a table with the given tablelayout class
testdb.createTableIfNotExists("testname", TestTableLayout.class);
`

TestTableLayout.java:
`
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
`