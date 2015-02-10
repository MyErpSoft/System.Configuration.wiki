You can add item to collection. ex:
```xml
<Table oid='t01'>
  <Name>Employes</Name>
  <Columns>
    <Column ref='co1' />
    <Column ref='c02' />
  </Columns>
</Table>

<Column oid='c01'>
  <Name>EmployeeId</Name>
  <DbType>int32</DbType>
</Column>

<Column oid='c02'>
  <Name>EmployeeName</Name>
  <DbType>string</DbType>
</Column>
```
In this example,`Columns` is readonly collection property, `c01` and `c02` is items,default action is add.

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

You can remove a base item,ex:
```xml
<Table oid='t01' action='edit'>
  <Columns>
    <Column ref='co1' action='remove' />
  </Columns>
</Table>
```