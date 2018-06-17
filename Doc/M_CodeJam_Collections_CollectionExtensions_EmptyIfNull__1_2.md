# CollectionExtensions.EmptyIfNull(*T*) Method (*T*[])
 

Returns an empty instance of the array for null values.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static T[] EmptyIfNull<T>(
	this T[] array
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function EmptyIfNull(Of T) ( 
	array As T()
) As T()
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member EmptyIfNull : 
        array : 'T[] -> 'T[] 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />The array.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of the array values</dd></dl>

#### Return Value
Type: *T*[]<br />The array or empty instance if the array is `null`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_CodeJam_Collections_CollectionExtensions_EmptyIfNull">EmptyIfNull Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />