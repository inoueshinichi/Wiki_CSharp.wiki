# C#　配列

## 参考
+ 
+ 

## 配列

### 1次元配列
```
int[] array;
var a = new int[3];
var b = new int[3] { 1,2,3 };
var c = new int[] { 4,5,6,7,8,9 };
var d = new [] { 10.0, 10.1, 10.2 };
float f = { 1.1f, 2.2f, 3.3f };
```

### 2次元配列
```
int[,] numbers;
string[,] names;
var a = new int[3,3];
var b = new [,]{ {1,2}, {3,4} };
int[,] e = { {5,6}, {7,8} };
```

### 3次元配列
```
var d3Arr = new int[3,3,3];
// 全要素数
var sum = d3Arr.Length; // 3*3*3=27
```

### ジャグ配列
```
int[][] jugArr = new []
{
  new [] {1,2},
  new [] {3,4}
}

// Rank
Rank rank = jug.Arr.Rank; // 2

// 次元毎の要素数
int elemsOfAxis = jugArr[0].GetLength; // 2
```

