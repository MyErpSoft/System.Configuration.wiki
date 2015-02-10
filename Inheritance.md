```xml
<Window oid='w01'>
   <Text>My window</Text>
   <Size>400,500</Size>
</Window>
    
<Window oid='w02' base='w01'>
    <Text>My new window</Text>
</Window>
```

In this example,`w02` base object is `w01`, so,`w02` Size property is 400,500,Text property is override, is `My new window`

