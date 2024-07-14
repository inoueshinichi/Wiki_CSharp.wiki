# C# リフレクション

## 参考
+ 
+ 

## リフレクション
+ プログラムのメタ情報を取得する

### 属性の取得
```
typeof(MyClass).GetCustomAttributes(true)
```

## C#コンパイラが使用する属性
+ System.AttributeUsageAttribute: 属性の使用方法を指定する
+ System.Diagnostics.ConditionalAttribute: 特定の条件を満たすときだけ、実行されるメソッドを作れる
+ System.ObsoluteAttribute: 型が旧式で使ってほしくないことを示すタグ.


## Attribute
+ 属性情報を関数やクラスに付与する
+ 自作Attributeクラスは, 既存Attributeクラスの派生

```
using System;

// 自作属性クラス
[AttributeUsage(AttributeTargets.All,
                AllowMultiple=false,
                Inherited=false)]
public class MyClassAttribAttribute : Attribute
{
  ...
}

// 自作属性の適用
[MyClassAttrib]
Class MyClass
{
  [MyClassAttrib] int X; // メンバー変数
  [MyClassAttrib] int Y { get; set; } // プロパティ
  [MyClassAttrib] int MyMethod([MyClassAttrib] int x) { return x; } // メソッド
}

// e.g.
// Conditional属性をつけたメソッドを使うことで
// #defineプリプロセッサで特定のシンボルが定義されているときだけ実行されるメソッドを定義できる

# define TEST
using System;
using System.Diagnostics;

class Program
{
  static void Main(string[] args)
  {
    ConditionalMethod();
  }
  
  [Conditional("TEST")]
  static void ConditionalMethod()
  {
    Console.WriteLine("`#define TEST`があれば実行される");
  }
}
```

### System.Runtime.CompileServices.IndexerNameAttribute
+ インデクサーを持たない言語からC#で定義したインデクサーにアクセスするためのメソッド名を定義する

### System.Runtime.InteropServices.DllImportAttribute
+ Win32APIなどのDllからメソッドをインポートする



