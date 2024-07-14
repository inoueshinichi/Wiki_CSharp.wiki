# C#のクラス関連

## 参考
+ 
+ 

## プロパティ
+ 利用者側からはフィールドに見える.
+ 実装者側からはメソッドのように実装できる特殊なメンバ関数

## アクセッサー
+ set/get
+ get/setの両方のパターン
+ getのみのパターン
+ 修飾子はpartial以外を利用可能

```
class AccessorSample
{
  private double _X;
  private int _Y;

  // get: OK, set: OK
  public Double X
  {
    public get { return _X; }
    public set { _X = value; }
  }

  // get: OK, set: NO
  public int Y
  {
    public get { return _Y; }
  }

  // get:OK, set: NO
  public double SquaredX
  {
    get { return X * X; }
  }

  // 自動実装プロパティ
  public float Z { get; set; }
}
```
