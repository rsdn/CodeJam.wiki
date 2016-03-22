# DictionaryExtensions.GetValueOrDefault(*TKey*, *TValue*) Method (IReadOnlyDictionary(*TKey*, *TValue*), *TKey*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns value associated with *key*, or default(TValue) if key does not exists in *dictionary*

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TValue GetValueOrDefault<TKey, TValue>(
	this IReadOnlyDictionary<TKey, TValue> dictionary,
	TKey key
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetValueOrDefault(Of TKey, TValue) ( 
	dictionary As IReadOnlyDictionary(Of TKey, TValue),
	key As TKey
) As TValue
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetValueOrDefault : 
        dictionary : IReadOnlyDictionary<'TKey, 'TValue> * 
        key : 'TKey -> 'TValue 

```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh136548" target="_blank">System.Collections.Generic.IReadOnlyDictionary</a>(*TKey*, *TValue*)<br />\[Missing <param name="dictionary"/> documentation for "M:CodeJam.Collections.DictionaryExtensions.GetValueOrDefault``2(System.Collections.Generic.IReadOnlyDictionary{``0,``1},``0)"\]</dd><dt>key</dt><dd>Type: *TKey*<br />\[Missing <param name="key"/> documentation for "M:CodeJam.Collections.DictionaryExtensions.GetValueOrDefault``2(System.Collections.Generic.IReadOnlyDictionary{``0,``1},``0)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "M:CodeJam.Collections.DictionaryExtensions.GetValueOrDefault``2(System.Collections.Generic.IReadOnlyDictionary{``0,``1},``0)"\]</dd><dt>TValue</dt><dd>\[Missing <typeparam name="TValue"/> documentation for "M:CodeJam.Collections.DictionaryExtensions.GetValueOrDefault``2(System.Collections.Generic.IReadOnlyDictionary{``0,``1},``0)"\]</dd></dl>

#### Return Value
Type: *TValue*<br />\[Missing <returns> documentation for "M:CodeJam.Collections.DictionaryExtensions.GetValueOrDefault``2(System.Collections.Generic.IReadOnlyDictionary{``0,``1},``0)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/hh136548" target="_blank">IReadOnlyDictionary</a>(*TKey*, *TValue*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_DictionaryExtensions">DictionaryExtensions Class</a><br /><a href="Overload_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault">GetValueOrDefault Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />