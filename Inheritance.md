```xml
<x:ObjectContainer
               xmlns="clr-namespace:System.Configuration.Core.Tests,System.Configuration.Core.Tests"
               xmlns:x="http://schemas.myerpsoft.com/configuration/2015"
               x:namespace="company.erp.demo">

  <Window x:name="baseWindow" >
    <Text>Hello, World!</Text>
  </Window>

  <Window x:name="newWindow" x:base="baseWindow" >
    <Text>Hello, It's new World!</Text>
  </Window>

</x:ObjectContainer>
```

In the example above,`newWindow` base object is `baseWindow`, so,Text property is override,value is `Hello, It's new World!`

```xml
<Window oid='w01'>
    <Text>My window</Text>
    <Size>400,500</Size>
    <Controls>
        <TextBox ref='t01' />
    </Controls>
</Window>

<TextBox oid='t01'>
    <Text>Search</Text>
</TextBox>

<Window oid='w02' base='w01'>
    <Text>My new window</Text>
</Window>

<TextBox layer='w02' oid='t01' action='edit'>
    <Text>Search now...</Text>
</TextBox>
```
In the example above,`w02` base object is `w01`, but I hope change `t01` text property. 
In classic object-oriented programming, you need `t02`  inherit from `t01`, `w02` inherit from `w01`,and remove t01 from the Controls collection property,and add new t01 to Controls.
In this solution, when the `w02` inherit from `w01`, automatically create a layer(name is `w02`).