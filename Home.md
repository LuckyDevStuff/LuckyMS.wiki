# LuckyMS
### Welcome to the LuckyMS Wiki.

###Getting Started

1.1 Create a connection to your mySQL service
`MySQLService service = new MySQLService("yourHostName", 3006, "username", password);`

1.2 Open the service connection
`service.connect();`

1.3 Close the server connection
`service.disconnect();`

2.1 Create a database (Active ServiceConnection needed)
`MySQLDatabase db = service.createDatabase("name");`

2.2 Delete a Database (Active ServiceConnection needed)
`service.deleteDatabase("name")`

2.3 Connect into a database. (Active ServiceConnection not needed)
`service.connectToDB("name");`

3. Create Table if not exists. (Active database connection needed)

You first need to create a class where you set the layout. As example, TestTableLayout.java.

In there you can use following statements:

`@ColumnAttributes(ColumnType.VARCHAR, 16) Column name;`
Creates a column called "name" wich is type varchar(16)

The ... stands for the column declaration.

`@NotNull ...`
Sets the column to not null.

`@Null ...`
Sets the column to null.

`@PrimaryKey ...`
Sets the column as a primary key.

`@Comment("test") ...`
Adds the comment "test" to the column.
