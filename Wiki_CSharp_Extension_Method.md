# C#の拡張メソッド

## 参考
+ 
+ 

## 拡張メソッド
+ 最初のパラメータがthis
+ 静的メソッド

### 用途
+ 元の型の派生型を定義
+ 元の型のコンパイルをし直すことなく,元の型に新しいインスタンスメソッドを追加する

```
static class xxxExtension
{
  public static int square(this int i)
  {
    return i*i;
  }
}
```

