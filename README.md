# reliable-interaction

**reliable-interaction** is a small .NET library written in C# that provides a fluent, type-safe way to build SQL statements programmatically. It includes support for standard SQL operations such as `SELECT`, `INSERT`, `UPDATE`, `DELETE`, joins, unions, table creation, and much more. The project also contains a companion `SQLiteSharp` library which simplifies interaction with SQLite databases.

## Repository Structure

```
SQLSharp.sln           – Visual Studio solution
packages/              – NuGet packages used by the projects

SQLiteSharp/           – SQLite helper library and connection wrappers
SQLiteSharpTester/     – Console application demonstrating SQLiteSharp usage
SQLSharp/              – Core fluent SQL builder classes
```

## Key Features

- **Fluent SQL Construction**: Classes such as `SQLSelectTable`, `SQLInsertTable`, `SQLUpdateTable`, `SQLDeleteTable`, and many others represent SQL clauses and statements.
- **Utility Helpers**: Common string helpers in `Utilities.cs` for building comma-separated lists.
- **SQLite Support**: `SQLiteSharp` project contains classes for working with `SQLiteConnection`, `SQLiteInsert`, `SQLiteSelect`, etc. A tester application demonstrates basic CRUD operations.

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/reliable-interaction.git
   cd reliable-interaction
   ```

2. **Open Solution**
   Open `SQLSharp.sln` in Visual Studio or your preferred .NET IDE.

3. **Restore NuGet Packages**
   The solution uses `Microsoft.Data.Sqlite` packages located under `packages/`. Visual Studio should restore them automatically.

4. **Build**
   Build the solution (Debug/Release) to compile both libraries and the tester application.

5. **Run the Tester**
   Launch `SQLiteSharpTester` project to see example usage of the `SQLiteSharp` helpers.

## Usage Example

```csharp
using SQLSharp;

var select = new SQLSelectTable("Employees")
    .AddColumns("Id", "Name", "Salary")
    .Where(new SQLWhereVar("Salary", ">", 50000))
    .OrderBy(new SQLOrderVar("Name"));

string sql = select.Build();
Console.WriteLine(sql); // SELECT Id, Name, Salary FROM Employees WHERE Salary > 50000 ORDER BY Name
```

The `SQLiteSharp` library wraps this functionality to execute queries against a SQLite database.

## Contribution

Feel free to open issues or submit pull requests. The code is structured to be simple and extensible; new SQL constructs can be added by creating corresponding classes under `SQLSharp`.

## License

This project is licensed under the [MIT License](LICENSE).

---

*Last updated: February 12, 2026*