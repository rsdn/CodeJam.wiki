# CollectionExtensions.EmptyIfNull(*T*) Method (IEnumerable(*T*))
 

Returns an empty instance of the collection for null values.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<T> EmptyIfNull<T>(
	this IEnumerable<T> source
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function EmptyIfNull(Of T) ( 
	source As IEnumerable(Of T)
) As IEnumerable(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member EmptyIfNull : 
        source : IEnumerable<'T> -> IEnumerable<'T> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The source.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of the collection values</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*)<br />The collection or empty instance if the collection is `null`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_CodeJam_Collections_CollectionExtensions_EmptyIfNull">EmptyIfNull Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />