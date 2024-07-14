# C#の非同期処理

## 参考
+ 
+ 

## async/await
+ JavaScriptやPythonのasync/awaitの先駆け
```
using System;

static async Task AsyncMethod()
{
  var httpClient = new WebClient { Encoding = Encoding.UTF8 };
  var html = await httpClient.DownloadStringTaskAsync(
    "http://msdn.microsoft.com/");
  
  Console.WriteLine(html);
}
```