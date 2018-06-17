# CollectionExtensions.DefaultIfEmpty(*T*) Method (List(*T*), *T*)
 

Returns a new collection with default value if the collection is empty.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static List<T> DefaultIfEmpty<T>(
	this List<T> collection,
	T defaultValue
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function DefaultIfEmpty(Of T) ( 
	collection As List(Of T),
	defaultValue As T
) As List(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member DefaultIfEmpty : 
        collection : List<'T> * 
        defaultValue : 'T -> List<'T> 

```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">System.Collections.Generic.List</a>(*T*)<br />The collection.</dd><dt>defaultValue</dt><dd>Type: *T*<br />The default value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of the collection values</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(*T*)<br />A new collection with default value if the collection is empty.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_CodeJam_Collections_CollectionExtensions_DefaultIfEmpty">DefaultIfEmpty Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />