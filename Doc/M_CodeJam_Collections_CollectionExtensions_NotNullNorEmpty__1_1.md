# CollectionExtensions.NotNullNorEmpty(*T*) Method (*T*[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Indicates whether the specified array is is not null nor empty.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
[ContractAnnotationAttribute("array:null => false")]
public static bool NotNullNorEmpty<T>(
	this T[] array
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
<ContractAnnotationAttribute("array:null => false")>
Public Shared Function NotNullNorEmpty(Of T) ( 
	array As T()
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
[<ContractAnnotationAttribute("array:null => false")>]
static member NotNullNorEmpty : 
        array : 'T[] -> bool 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />The collection to test.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the *array* parameter is not null nor empty; otherwise, `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_CodeJam_Collections_CollectionExtensions_NotNullNorEmpty">NotNullNorEmpty Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />