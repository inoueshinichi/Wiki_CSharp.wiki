# C#の構造体

## 参考
+ 
+ 

## 構造体 Struct
+ 利用方針: 16バイト以下のデータに使う
+ 参照ではなく値となる(newでスタック上にメモリが配置される)
+ メモリはヒープにはない
+ パラメータなし
+ コンストラクタ禁止
+ デストラクタ禁止
+ 継承階層を持たない
+ 暗黙的にValueTypeクラスを継承している
+ メンバーは全て既定値(0,false,null)で初期化される
+ 循環参照の禁止
+ メンバーのアクセス修飾子をprotectedまたはprotected internalにできない
+ Override可能なものは, System.ValueTypeから継承する
+ ToString()やEquals()メソッドのみ利用設定可能
+ インターフェース実装は可能
```
struct SampleData
{
  ...
}
```

