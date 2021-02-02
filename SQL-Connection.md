# SqlConnection
An instance of SqlConnection is used to connect to a database.

### Example Usages
Using root user, localhost and no password
```csharp
SqlConnection dbCon = SqlConnection.Instance();
dbCon.DatabaseName = "blurr";
try
{
    if (dbCon.Connect())
    {
         // connected to the database successfully.
    }
}
catch (Exception ex)
{
    // failed to connect to the database.
}
```

Setting user, IP and password
```csharp
SqlConnection dbCon = SqlConnection.Instance();
dbCon.DatabaseName = "blurr";
dbCon.DatabaseUser = "admin";
dbCon.DatabaseIp = "123.123.0.12";
dbCon.DatabasePassword = "super_secure_password";
try
{
    if (dbCon.Connect())
    {
         // connected to the database successfully.
    }
}
catch (Exception ex)
{
    // failed to connect to the database.
}
```