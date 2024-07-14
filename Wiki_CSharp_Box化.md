# C#のボックス化(値型を参照型でラッピングする)
+ object or interface = struct

## 参考
+ 
+ 

## ボックス化
+ 【注意】ボックス化の際は, 毎回新規の参照型が生成される
```
e.g.

struct Counter 
{
  int count;
  public override string ToString()
  {
    ++count;
    return count.ToStrong();
  }
}

var x = new Counter();
var y = (object)x; // 参照型yが生成される
y.ToString();

```