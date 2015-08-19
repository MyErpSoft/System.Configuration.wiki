你可以向一个集合中添加新的元素，例如:
```xml
<x:ObjectContainer
               xmlns="clr-namespace:System.Configuration.Core.Tests,System.Configuration.Core.Tests"
               xmlns:x="http://schemas.myerpsoft.com/configuration/2015"
               x:namespace="company.erp.demo">

  <!--有一个按钮，集合包含2项。-->
  <Button x:name="A1" >
    <Text>A1</Text>
    <Controls>
      <Button x:ref="A1_1" />
      <Button x:ref="A1_2" />
    </Controls>
  </Button>

  <Button x:name="A1_1" >
    <Text>A1_1</Text>
  </Button>

  <Button x:name="A1_2" >
    <Text>A1_2</Text>
  </Button>
</x:ObjectContainer>
```
在这个例子中，我们向`A1`这个对象的Controls集合添加了两个新的元素 `A1_1`和`A1_2`。

在派生类或差量文件中，你也可以从已有的元素中删除数据，例如下面的派生类 `B1`删除了数据`A1_2`但又新增了一笔记录`B1_1`。

```xml
  <Button x:name="B1" x:base="A1">
    <Text>B1</Text>
    <Controls>
      <Button x:ref="A1_2" x:action="remove" />
      <Button x:ref="B1_1" />
    </Controls>
  </Button>

  <Button x:name="B1_1" >
    <Text>B1_1</Text>
  </Button>
```

If collection property can read/write, `Columns` value is object reference.
```xml
<Table oid='t01'>
  <Name>Employes</Name>
  <Columns ref='c00' />
</Table>

<ColumnCollection oid='c00'>
    <Column ref='co1' />
    <Column ref='c02' />
</ColumnCollection>

<Column oid='c01'>
  <Name>EmployeeId</Name>
  <DbType>int32</DbType>
</Column>

<Column oid='c02'>
  <Name>EmployeeName</Name>
  <DbType>string</DbType>
</Column>
```
