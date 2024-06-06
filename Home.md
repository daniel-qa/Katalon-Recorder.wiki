# Katalon


## 迴圈

* **while** 
```
storeEval  |  5  |  pages
storeEval  |  1  |  pageIndex
while | ${pageIndex}<${pages}
click  |  do something
storeEval | ${pageIndex} + 1 | pageIndex
endWhile
```



## 儲存變量/取得內容
https://www.jianshu.com/p/9f55dffbb652

### storeText
将文本赋予某个变量
```
storeText   //div[@class='myclass']/div     text   
```

### storeAttribute

这个命令很重要，有的时候我们只想要一个html标签里的某一个属性，就可以用这个命令。

```
storeAttribute    //a[@class='myclass']@href      x

```