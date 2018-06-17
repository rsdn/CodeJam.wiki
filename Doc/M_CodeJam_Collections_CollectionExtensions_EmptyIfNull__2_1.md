# CollectionExtensions.EmptyIfNull(*TKey*, *TValue*) Method (Dictionary(*TKey*, *TValue*), IEqualityComparer(*TKey*))
 

Returns an empty instance of the dictionary for null values.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static Dictionary<TKey, TValue> EmptyIfNull<TKey, TValue>(
	this Dictionary<TKey, TValue> dictionary,
	IEqualityComparer<TKey> comparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function EmptyIfNull(Of TKey, TValue) ( 
	dictionary As Dictionary(Of TKey, TValue),
	comparer As IEqualityComparer(Of TKey)
) As Dictionary(Of TKey, TValue)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member EmptyIfNull : 
        dictionary : Dictionary<'TKey, 'TValue> * 
        comparer : IEqualityComparer<'TKey> -> Dictionary<'TKey, 'TValue> 

```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">System.Collections.Generic.Dictionary</a>(*TKey*, *TValue*)<br />The dictionary.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />The comparer.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>The type of the key.</dd><dt>TValue</dt><dd>The type of the value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(*TKey*, *TValue*)<br />The dictionary or `null` if the dictionary is `null`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(*TKey*, *TValue*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_CodeJam_Collections_CollectionExtensions_EmptyIfNull">EmptyIfNull Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />