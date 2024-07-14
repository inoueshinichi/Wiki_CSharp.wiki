# C# unsafe

## 参考
+
+

## unsafeコンテキスト
+ unsafeスコープ内でポインターを使用できる
+ オブジェクトの再配置を回避する・・・fixed
```
// e.g. 1
public unsafe struct Node
{
  public int Value;
  public Node* Left;
  public Node* Right;
};

// e.g. 2
public unsafe struct Node
{
  public int Value;
  public unsafe Node* Left;
  public unsafe Node* Right;
}

// e.g. 3
using System;

class Program
{
  static void Main(string[] args)
  {
    int x = 0x12345678;
    byte[] b = new byte[4];
    unsafe
    {
      byte* p = (byte*)&x;
      b[0] = p[0]; // *(p)
      b[1] = p[1]; // *(p+1)
      b[2] = p[2]; // *(p+2)
      b[3] = p[3]; // *(p+3)
    }

    foreach(var item in b)
    {
      Console.WriteLine("{0:x}", item);
    }
  } // Main
} // Program
```
+ ポインタはObjectへのボックス化ができない.


### GCによるオブジェクトヒープの再配置を防ぐ(fixed)
+ 参照型のフィールドに対するアドレス取得
+ 配列に対するアドレス取得
+ 文字列のアドレス取得
```

```
