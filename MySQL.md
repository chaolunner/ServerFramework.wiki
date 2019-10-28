MySQL Install
---

[MySQL Installer Download](https://dev.mysql.com/downloads/installer/)

Connect C# to MySQL
---

Add Reference **MySql.Data.dll** from `C:\Program Files (x86)\MySQL\Connector NET 8.0\Assemblies\v4.5.2` to your Visual Studio Project.

PS: You can find **MySql.Data.chm** API at `C:\Program Files (x86)\MySQL\MySQL for Visual Studio 1.2\Documentation`.

Access to MySQL Database
---

```
using MySql.Data.MySqlClient;

namespace MySqlTest
{
  class Program
  {
    static void Main(string[] args)
    {
      string connStr = "Database=test001;datasource=127.0.0.1;port=3306;user=root;pwd=1234;";
      MySqlConnection conn = new MySqlConnection(connStr);

      conn.Open();

      #region Query
      MySqlCommand cmd = new MySqlCommand("select * from user", conn);

      MySqlDataReader reader = cmd.ExecuteReader();

      while (reader.Read())
      {
        string username = reader.GetString("username");
        string password = reader.GetString("password");
        Console.WriteLine(username + " : " + password);
      }

      reader.Close();
      #endregion

      #region Insert
      string username = "test"; string password = "test";

      // There is the possibility of being attacked by SQL injection.
      // MySqlCommand cmd = new MySqlCommand("insert into user set username = '" + username + "'" + ",password='" + password + "'", conn);

      // SQL injection attacks can be effectively prevented by using the following methods.
      MySqlCommand cmd = new MySqlCommand("insert into user set username =@username, password=@pwd", conn);
      cmd.Parameters.AddWithValue("username", username);
      cmd.Parameters.AddWithValue("pwd", password);

      cmd.ExecuteNonQuery();
      #endregion

      #region Delete
      MySqlCommand cmd = new MySqlCommand("delete from user where id = @id", conn);

      cmd.Parameters.AddWithValue("id", 1);
      cmd.ExecuteNonQuery();
      #endregion

      #region Update
      MySqlCommand cmd = new MySqlCommand("update user set password = @pwd where id = 2", conn);

      cmd.Parameters.AddWithValue("pwd", test);
      cmd.ExecuteNonQuery();
      #endregion

      conn.Close();

      Console.ReadKey();
    }
  }
}
```

Create Schema
---

Right-click in the **SCHEMAS** window to create schema.

[[https://github.com/chaolunner/ServerFramework/wiki/images/mysql_create_schema.png]]

Create Table
---

Right-click the **Tables** in the schema you created to create table.

[[https://github.com/chaolunner/ServerFramework/wiki/images/mysql_create_table.png]]

Enter Table name and Add some Columns.

[[https://github.com/chaolunner/ServerFramework/wiki/images/mysql_user_table.png]]

[[https://github.com/chaolunner/ServerFramework/wiki/images/mysql_result_table.png]]

Binding result table's **userid** to user table's **id**.

[[https://github.com/chaolunner/ServerFramework/wiki/images/mysql_result_foreign_keys.png]]

Change Password
---

- `cd C:\Program Files\MySQL\MySQL Server 8.0\bin`
- `mysql -u root -p` Enter you old password.
- `ALTER USER 'root'@'localhost' IDENTIFIED BY 'root-password';` Replace **root-password** to you new password.

Export Data
---

[[https://github.com/chaolunner/ServerFramework/wiki/images/mysql_data_export.png]]

[[https://github.com/chaolunner/ServerFramework/wiki/images/mysql_data_export_settings.png]]

Import Data
---

[[https://github.com/chaolunner/ServerFramework/wiki/images/mysql_data_import.png]]

[[https://github.com/chaolunner/ServerFramework/wiki/images/mysql_data_import_settings.png]]