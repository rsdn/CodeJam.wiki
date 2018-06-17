# CollectionExtensions.DefaultIfEmpty(*TKey*, *TValue*) Method (Dictionary(*TKey*, *TValue*), *TKey*, *TValue*, IEqualityComparer(*TKey*))
 

Returns a new dictionary with default value if the dictionary is empty.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static Dictionary<TKey, TValue> DefaultIfEmpty<TKey, TValue>(
	this Dictionary<TKey, TValue> dictionary,
	TKey defaultKey,
	TValue defaultValue,
	IEqualityComparer<TKey> comparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function DefaultIfEmpty(Of TKey, TValue) ( 
	dictionary As Dictionary(Of TKey, TValue),
	defaultKey As TKey,
	defaultValue As TValue,
	comparer As IEqualityComparer(Of TKey)
) As Dictionary(Of TKey, TValue)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member DefaultIfEmpty : 
        dictionary : Dictionary<'TKey, 'TValue> * 
        defaultKey : 'TKey * 
        defaultValue : 'TValue * 
        comparer : IEqualityComparer<'TKey> -> Dictionary<'TKey, 'TValue> 

```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">System.Collections.Generic.Dictionary</a>(*TKey*, *TValue*)<br />The dictionary.</dd><dt>defaultKey</dt><dd>Type: *TKey*<br />The default key.</dd><dt>defaultValue</dt><dd>Type: *TValue*<br />The default value.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />The comparer.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>The type of the key.</dd><dt>TValue</dt><dd>The type of the value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(*TKey*, *TValue*)<br />A new dictionary with default key and value if the dictionary is empty.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(*TKey*, *TValue*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_CodeJam_Collections_CollectionExtensions_DefaultIfEmpty">DefaultIfEmpty Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />