# DictionaryExtensions.AddOrUpdate(*TKey*, *TValue*) Method (IDictionary(*TKey*, *TValue*), *TKey*, Func(*TKey*, *TValue*), Func(*TKey*, *TValue*, *TValue*))
 

Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> by using the specified function if the key already exists.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static TValue AddOrUpdate<TKey, TValue>(
	this IDictionary<TKey, TValue> dictionary,
	TKey key,
	Func<TKey, TValue> addValueFactory,
	Func<TKey, TValue, TValue> updateValueFactory
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AddOrUpdate(Of TKey, TValue) ( 
	dictionary As IDictionary(Of TKey, TValue),
	key As TKey,
	addValueFactory As Func(Of TKey, TValue),
	updateValueFactory As Func(Of TKey, TValue, TValue)
) As TValue
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member AddOrUpdate : 
        dictionary : IDictionary<'TKey, 'TValue> * 
        key : 'TKey * 
        addValueFactory : Func<'TKey, 'TValue> * 
        updateValueFactory : Func<'TKey, 'TValue, 'TValue> -> 'TValue 

```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">System.Collections.Generic.IDictionary</a>(*TKey*, *TValue*)<br />The dictionary.</dd><dt>key</dt><dd>Type: *TKey*<br />The key to be added or whose value should be updated</dd><dt>addValueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TKey*, *TValue*)<br />The function used to generate a value for an absent key</dd><dt>updateValueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(*TKey*, *TValue*, *TValue*)<br />The function used to generate a new value for an existing key based on the key's existing value</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "M:CodeJam.Collections.DictionaryExtensions.AddOrUpdate``2(System.Collections.Generic.IDictionary{``0,``1},``0,System.Func{``0,``1},System.Func{``0,``1,``1})"\]</dd><dt>TValue</dt><dd>\[Missing <typeparam name="TValue"/> documentation for "M:CodeJam.Collections.DictionaryExtensions.AddOrUpdate``2(System.Collections.Generic.IDictionary{``0,``1},``0,System.Func{``0,``1},System.Func{``0,``1,``1})"\]</dd></dl>

#### Return Value
Type: *TValue*<br />The new value for the key. This will be either be addValue (if the key was absent) or the result of updateValueFactory (if the key was present).

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(*TKey*, *TValue*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_DictionaryExtensions">DictionaryExtensions Class</a><br /><a href="Overload_CodeJam_Collections_DictionaryExtensions_AddOrUpdate">AddOrUpdate Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />