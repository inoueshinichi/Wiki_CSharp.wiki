# C# デリゲート

## 参考
+
+

## デリゲート
+ C/C++の関数ポインターと機能同じ
+ メソッドを参照する変数を作るための型
+ コールバックオブジェクトの型
+ すべてのデリゲート型は, 暗黙的にDelegateクラスを継承する
+ ラムダ式で置き換え可能
+ `修飾子 delegate 型名 or void デリゲート名<型パラメータ>(パラメータリスト) 型パラメータの制約`
```
// e.g.
delegate T BinaryOperator<T>(T left, T right)
```

## 汎用デリゲート
+ ActionとFunc

### 汎用デリゲート一覧
| 戻り値 | 引数 | 式 |
| :-- | :-- | :-- |
| void | なし | `public delegate void Action()` |
| void | T | `public delegate void Action<in T>(T obj)` |
| TResult | なし | `public delegate TResult Func<out TResult>()` |
| TResult | T | `public delegate TResult Func<in T, out TResult>(T arg)` |
+ Tはmax16個まで用意されている
+ デリゲート名やパラメータ名に意図を米たい場合だけ, 自分でデリゲートを定義する

## System.Delegate型
| 式 | 意味 | 内容 |
| :-- | :-- | :-- |
| *.Method | プロパティ | メソッド情報 |
| *.Target | プロパティ | 参照先インスタンス or null (staticメソッド) |
| *.Combine() | メソッド | 2つのメソッドを結合して, マルチキャストデリゲート |
| *.Remove() | メソッド | マルチデリゲートからデリゲートを取り除く |

### 例1
```
using System;

static void Main()
{
  Func<int, int, int> f = Add;
  Console.WriteLine(f(2,3));
}

static int Add(int x, int y)
{
  return x * y;
}
```

### 例2
```
using System;

class RangeChecker
{
  public int Min { get; set; }
  public int Max { get; set; }
  public bool Check(int i)
  {
    return i >= Min && i <= Max;
  }
}

// 現在
static void Main()
{
  var c = new RangeChecker { Min = 5, Max = 10; };
  Func<int, bool> f = c.Check; 
  Console.WriteLine(f(8));
}

// 旧来
delegate int BinaryOperator(int x, int y); // デリゲート(C/C++でいう関数ポインタ型の定義)

static int Add(int x, int y) 
{
  return x + y;
}

static void Main()
{
  BinaryOperator f = new BinaryOperator(Add);
  Console.WriteLine(f(2,3));
}
```

## マルチキャストデリゲート
+ デリゲート関数をStackできる機能
+ Observerパターンと同じ

```
static void A_Func() { Console.WriteLine('A Func'); }
static void B_Func() { Console.WriteLine('B Func'); }
static void C_Func() { Console.WriteLine('C Func'); }

static void Main()
{
  Action d = A;
  d += B;
  d += C;
  d -= C;
  // A,B
  if (d != null) 
  {
    d(); // 2つのメソッド(A,B)が逐次実行
  }
}
```

## デリゲートの非同期呼び出し
+ C#4.0以降, Taskがメイン
+ BeginInvoke() : 開始
+ endInvoke() : 待ち&結果取得

```
// C#4.0以前のやり方の例
using System;
using System.Threading;

class Program
{
  // ワーカースレッドで起動
  static void Worker(int id)
  {
    for (int i=0; i<3; i++)
    {
      Thread.Sleep(100); // 100ms
      Console.WriteLine("ID: ${id}, i=${i}");
    }
  }

  // メインスレッド
  static void Main()
  {
    // デリゲートの登録
    Action<int> d1 = Worker;
    Action<int> d2 = Worker;
  
    // スレッドプールにデリゲートを投げる
    var r1 = d1.BeginInvoke(1, null, null);
    var r2 = d2.BeginInvoke(2, null, null);
  
    // 非同期なのですぐにここに到達する
  
    // 待ち & 結果取得
    d1.EndInvoke();
    d2.EndInvoke();
  }
}
```

## 匿名関数
+ JavaScriptの匿名関数と同じ
+ ラムダ式を適用できる
+ ラムダ式を使うと型推論が働く

```
// ラムダ式による型推移論
Func<int,int> a = x => x * x; // ラムダ式
Func<int,int> b = (int x) => x + x; // ラムダ式
Action<int,int> c = (int x, int y) => Console.WriteLine(x+y); // ラムダ式
Action f = () => Console.WriteLine("Lambda Function");

// 匿名メソッド方式(delegateキーワードがつく)
Func<int,int> g = delegate(int x) { return x*x; } // 匿名メソッド式

// カスタムデリゲート + 匿名メソッド式
public delegate T MyDelegateMethod<T>(T x, T y);
MyDelegateMethod cbDelFunc = delegate(int x, int y) { return x + y; }
```

## ラムダ式
+ 代入先がExpression型(System.Ling.Expressions)の場合, デリゲートではなく, 式ツリーにコンパイルされる
```
Expression<Func<int,int>> f = x => x*x;
f.Body.NodeType; // Multiply
f.Parameters[0].Name; // x
```



