# DictionaryExtensions.AddOrUpdate(*TKey*, *TValue*) Method (ConcurrentDictionary(*TKey*, *TValue*), *TKey*, Func(*TKey*, *TValue*))
 

Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary(TKey, TValue)</a> by using the specified function if the key already exists.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static TValue AddOrUpdate<TKey, TValue>(
	this ConcurrentDictionary<TKey, TValue> dictionary,
	TKey key,
	Func<TKey, TValue> valueFactory
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AddOrUpdate(Of TKey, TValue) ( 
	dictionary As ConcurrentDictionary(Of TKey, TValue),
	key As TKey,
	valueFactory As Func(Of TKey, TValue)
) As TValue
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member AddOrUpdate : 
        dictionary : ConcurrentDictionary<'TKey, 'TValue> * 
        key : 'TKey * 
        valueFactory : Func<'TKey, 'TValue> -> 'TValue 

```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">System.Collections.Concurrent.ConcurrentDictionary</a>(*TKey*, *TValue*)<br />The dictionary.</dd><dt>key</dt><dd>Type: *TKey*<br />The key to be added or whose value should be updated</dd><dt>valueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TKey*, *TValue*)<br />The function used to generate a value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "M:CodeJam.Collections.DictionaryExtensions.AddOrUpdate``2(System.Collections.Concurrent.ConcurrentDictionary{``0,``1},``0,System.Func{``0,``1})"\]</dd><dt>TValue</dt><dd>\[Missing <typeparam name="TValue"/> documentation for "M:CodeJam.Collections.DictionaryExtensions.AddOrUpdate``2(System.Collections.Concurrent.ConcurrentDictionary{``0,``1},``0,System.Func{``0,``1})"\]</dd></dl>

#### Return Value
Type: *TValue*<br />The new value for the key.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(*TKey*, *TValue*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_DictionaryExtensions">DictionaryExtensions Class</a><br /><a href="Overload_CodeJam_Collections_DictionaryExtensions_AddOrUpdate">AddOrUpdate Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />