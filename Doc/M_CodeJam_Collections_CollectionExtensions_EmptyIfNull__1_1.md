# CollectionExtensions.EmptyIfNull(*T*) Method (List(*T*))
 

Returns an empty instance of the collection for null values.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static List<T> EmptyIfNull<T>(
	this List<T> collection
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function EmptyIfNull(Of T) ( 
	collection As List(Of T)
) As List(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member EmptyIfNull : 
        collection : List<'T> -> List<'T> 

```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">System.Collections.Generic.List</a>(*T*)<br />The collection.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of the collection values</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(*T*)<br />The collection or empty instance if the collection is `null`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_CodeJam_Collections_CollectionExtensions_EmptyIfNull">EmptyIfNull Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />