# LuckyMS
### Welcome to the LuckyMS Wiki.

1.1 Create a Connection to your MySQL Service
`MySQLService service = new MySQLService("yourHostName", 3666, "username", password);`

1.2 Open the service Connection
`service.connect();`

1.3 Close the Server Connection
`service.disconnect();`

2.1 Create a Database (Service Connection needed)
`MySQLDatabase db = service.createDatabase("name");`

2.2 Delete a Database (Service Connection needed)
`service.deleteDatabase("name")`