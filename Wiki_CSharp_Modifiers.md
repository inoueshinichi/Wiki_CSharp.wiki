# C#の修飾子

## 参考
+ 
+ 

## アクセシビリティ
| シンボル | 効果 |
| :-- | :-- |
| public | アセンブリスコープも超えて全てに公開 |
| protected | アセンブリスコープ超えてかつ派生クラスのみに公開 |
| internal | アセンブリスコープのみに公開. ※ デフォルト |
| protected internal | アセンブリスコープ内かつ派生クラスに公開 |
| private | 自身クラス内のみに公開 |
+ 名前空間直下は, public or internal

## 継承
| シンボル | 効果 |
| :-- | :-- |
| abstract | 抽象化(制約) メソッド/プロパティ/インデクサ/イベントに対して抽象化すべき |
| sealed | 派生クラスでメンバの作成を禁止 (シールを貼って蓋をする) |
| virtual | 仮想 |
| new | 派生クラスで基底クラスのメンバを完全に隠蔽する |

## 分割定義 partial

## 安全でないコード unsafe

## 読み込みのみ
+ readonly
+ フィールド初期化子 or クラスコンストラクタ以外で値の代入ができない

## volatile
+ コンパイラにシングルスレッド前提の最適化を行わないように指示

## const
+ 定数&static扱い
+ コンパイル時にリテラルになる.
+ dllにconstとして埋め込むのは, バッドプラクティス
+ readonly staticを使うべし.

## extern
+ 外部メソッド
+ メソッド本体の実装がアセンブリの外側から与えられる
```
e.g. アンマネージのDLL(C/C++実装)を呼び出す

class Program
{
  [DllImport]
  extern static <RetType> func(<ArgType>);
}
```

## ref
+ 参照マークヒント
+ 実引数/仮引数の両方に必要
```
using System;

int a = 0;

void f(ref int a) {
 a = 10;
}

f(ref a);

ConsoleWrite('a = ${a}'); // a = 10
```

## out
+ 関数スコープを抜けるまでに必ず値を代入することを約束するマーク
+ 仮引数に必要
```
using System;

int b = 0;

void f(ref out b) {
  ...
  b = 20;
} 

f(ref b);

ConsoleWrite('b = ${b}'); // a = 20
```

## 名前付き引数渡し
```
// 名前付き引数
void namedFunc(x:1, y:1);
```