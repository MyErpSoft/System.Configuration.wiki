让我们使用一个 Hello, World! 开始愉快之旅，我们可以建立一个dcxml为后缀的文本文件，其实内部是xml格式。

```xml
<?xml version="1.0" encoding="utf-8" ?>
<x:ObjectContainer
               xmlns="clr-namespace:System.Configuration.Core.Tests,System.Configuration.Core.Tests"
               xmlns:x="http://schemas.myerpsoft.com/configuration/2015"
               x:namespace="company.erp.demo">

  <Window x:name="frmMain" >
    <Text>Hello, World!</Text>
  </Window>

</x:ObjectContainer>
```

在上面的例子中，我们创建了一个类型为`Window`的实例，并且对他的`Text`属性赋值为`Hello, World!`

要运行这个例子，可以找到测试用例项目，有个`BasicTest.cs`，在那里你可以看到如何将这个配置文件加载成`Window`对象。


