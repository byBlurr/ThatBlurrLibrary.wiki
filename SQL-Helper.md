# SQL Helper Methods
SqlHelper provides helper methods for SQL commands that are often used.

### Examples
INSERT INTO example
```csharp
string table = "example_table";      // The table you wish to insert into
string[] columns = { "id", "name" }; // The columns you wish to insert
object[] values = { 0, "Steve" };    // The values for these columns

// Setup a connection
SqlConnection dbCon = SqlConnection.Instance();
dbCon.DatabaseName = "blurr";

// Connect to the database and perform the command
try
{
    SqlHelper.InsertIntoTable(dbCon, table, columns, values);
    Console.WriteLine($"Data inserted into table {table}.");
}
catch (Exception ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
```

UPDATE example
```csharp
string table = "example_table";      // The table you wish to update
string[] columns = { "id", "name" }; // The columns you wish to update
object[] values = { 0, "Steve" };    // The values for these columns
string where = "id = '2'";           // Where you would like to update

// Setup a connection
SqlConnection dbCon = SqlConnection.Instance();
dbCon.DatabaseName = "blurr";

// Connect to the database and perform the command
try
{
    SqlHelper.UpdateTable(dbCon, table, columns, values, where);
    Console.WriteLine($"Data updated in table {table}.");
}
catch (Exception ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
```

SELECT example (w/o where)
```csharp
string table = "example_table";      // The table you wish to update
string[] columns = { "id", "name" }; // The columns you wish to update

// Setup a connection
SqlConnection dbCon = SqlConnection.Instance();
dbCon.DatabaseName = "blurr";

// Connect to the database and perform the command
try
{
    List<Person> data = SqlHelper.SelectDataFromTable<Person>(dbCon, table, columns);
    foreach (Person d in data)
    {
        Console.WriteLine(d.ToString());
    }
}
catch (Exception ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
```

SELECT example (w/ where)
```csharp
string table = "example_table";      // The table you wish to update
string[] columns = { "id", "name" }; // The columns you wish to update
string where = "id = '2'";           // Where you would like to update

// Setup a connection
SqlConnection dbCon = SqlConnection.Instance();
dbCon.DatabaseName = "blurr";

// Connect to the database and perform the command
try
{
    List<Person> data = SqlHelper.SelectDataFromTable<Person>(dbCon, table, columns, where);
    foreach (Person d in data)
    {
        Console.WriteLine(d.ToString());
    }
}
catch (Exception ex)
{
    Console.WriteLine($"Error: {ex.Message}");
}
```