```xml
<DbColumn oid = "a01">
  <Name>EmployeeCode</Name>
  <DbType>string</DbType>
</DbColumn>

<BusinessField oid = "a02">
  <Name>Code</Name>
  <MappingTo ref="a01" />
</BusinessField>
```

In this example, `MappingTo` property reference to `a01` object