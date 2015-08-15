Secondary development, in fact, is to amend the existing achievements, for example, modify the properties of existing objects, or add a new object.
And inheritance is very similar, but the difference is that inheritance is to create a new object modification does not affect the original object, but does not create a new object of secondary development, modification affecting the original object.

二次开发，实际上就是对已有的成果进行修正，例如，修改现有对象的属性，或新增一个对象。
与继承很类似，但区别在于，继承是创建一个新的对象修改，并不影响原对象，但二次开发没有创建新对象，修改影响了原对象。

`DiffTest_1.dcxml`
```xml
<?xml version="1.0" encoding="utf-8" ?>
<x:ObjectContainer
               xmlns="clr-namespace:System.Configuration.Core.Tests,System.Configuration.Core.Tests"
               xmlns:x="http://schemas.myerpsoft.com/configuration/2015"
               x:namespace="company.erp.demo">

  <Window x:name="f1" >
    <Text>demo1</Text>
  </Window>

  <Window x:name="f3" >
    <Text>demo3</Text>
  </Window>
  
</x:ObjectContainer>
```

`DiffTest_2.dcxml`
```xml
<?xml version="1.0" encoding="utf-8" ?>
<x:ObjectContainer
               xmlns="clr-namespace:System.Configuration.Core.Tests,System.Configuration.Core.Tests"
               xmlns:x="http://schemas.myerpsoft.com/configuration/2015"
               x:namespace="company.erp.demo">

  <Window x:name="f2" >
    <Text>demo2</Text>
  </Window>

  <Window x:name="f3" x:action="edit">
    <Text>demo3 new</Text>
  </Window>
  
</x:ObjectContainer>
```