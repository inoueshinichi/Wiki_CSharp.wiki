# C#の可変長引数

## 参考
+ 
+ 

## 可変長引数
+ C#では, パラメータ配列で実現
```
void vaFunc(params object[] p) {
  ...
}

vaFunc(10, 20, 30);
```

