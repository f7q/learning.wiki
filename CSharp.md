# Note
[チュートリアル](https://www.microsoft.com/net/tutorials/csharp/getting-started)  
  
[WEB実行](https://www.microsoft.com/net/learn/languages)  
```csharp
string @if = "予約語を変数として使う";
System.Console.WriteLine(nameof(@if) + $"={@if}");
```

```csharp
System.Console.WriteLine(null ?? "nullだったら文字を返す");
```

名前付き引数  
```csharp
bool Exists(int id)
{
  return this.IsExists(test: "aaa");
}

bool IsExists(int id = 10, string test)
{
  return false;
}
```