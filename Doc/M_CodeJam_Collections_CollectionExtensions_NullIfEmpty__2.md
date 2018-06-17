# CollectionExtensions.NullIfEmpty(*TKey*, *TValue*) Method (Dictionary(*TKey*, *TValue*))
 

Returns `null` if the dictionary is empty.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static Dictionary<TKey, TValue> NullIfEmpty<TKey, TValue>(
	this Dictionary<TKey, TValue> dictionary
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function NullIfEmpty(Of TKey, TValue) ( 
	dictionary As Dictionary(Of TKey, TValue)
) As Dictionary(Of TKey, TValue)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member NullIfEmpty : 
        dictionary : Dictionary<'TKey, 'TValue> -> Dictionary<'TKey, 'TValue> 

```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">System.Collections.Generic.Dictionary</a>(*TKey*, *TValue*)<br />\[Missing <param name="dictionary"/> documentation for "M:CodeJam.Collections.CollectionExtensions.NullIfEmpty``2(System.Collections.Generic.Dictionary{``0,``1})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>The type of the key.</dd><dt>TValue</dt><dd>The type of the value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(*TKey*, *TValue*)<br />`null` if the dictionary is empty.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(*TKey*, *TValue*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_CodeJam_Collections_CollectionExtensions_NullIfEmpty">NullIfEmpty Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />