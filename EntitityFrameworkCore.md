### Connection
サポート中の各DBのコネクション文字列
```json
{
  "ConnectionStrings": {  
    "InMemory": "特殊",
    "DefaultSQLiteConnection": "Data Source=WebApplication.db",
    "DataSQLiteConnection": "Data Source=C:\\usersdatabase.sqlite",
    "Server=(localdb)\mssqllocaldb;Database=NewDb;Trusted_Connection=True;",
    "DataAccessPostgreSqlProvider":  "User ID=f7Q;Password=1234;Host=localhost;Port=5432;Database=mydb;Pooling=true;"
  },
  "ConnectionStrings": {
  }
}
```
### View
サポート情報なし

### Raw SQL
Dapper製品によるORマッピング

### 同一DbContextによるデータベース切替
SQLの実行の切替までできれば可能。  

### マルチテナント
ChangeDatabaseメソッドが用意されているが、
非サポート
とりわけ、ブログ情報が少ない。

