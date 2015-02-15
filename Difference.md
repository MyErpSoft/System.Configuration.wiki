Secondary development, in fact, is to amend the existing achievements, for example, modify the properties of existing objects, or add a new object.
And inheritance is very similar, but the difference is that inheritance is to create a new object modification does not affect the original object, but does not create a new object of secondary development, modification affecting the original object.

二次开发，实际上就是对已有的成果进行修正，例如，修改现有对象的属性，或新增一个对象。
与继承很类似，但区别在于，继承是创建一个新的对象修改，并不影响原对象，但二次开发没有创建新对象，修改影响了原对象。

`basic.xml`
```xml
<Column oid='c02'>
  <Name>EmployeeName</Name>
  <DbType>string</DbType>
  <Size>60</Size>
</Column>
```

`diff.xml`
```xml
<Column oid='c02' action='edit'>
  <Size>20</Size>
</Column>
```