# DictionaryExtensions.GetValueOrDefault(*TKey*, *TValue*, *TResult*) Method (ConcurrentDictionary(*TKey*, *TValue*), *TKey*, Func(*TKey*, *TValue*, *TResult*), Func(*TKey*, *TResult*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns value associated with *key*, or value returned by *defaultValueFactory* if key does not exists in *dictionary*

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TResult GetValueOrDefault<TKey, TValue, TResult>(
	this ConcurrentDictionary<TKey, TValue> dictionary,
	TKey key,
	Func<TKey, TValue, TResult> resultSelector,
	Func<TKey, TResult> defaultValueFactory
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetValueOrDefault(Of TKey, TValue, TResult) ( 
	dictionary As ConcurrentDictionary(Of TKey, TValue),
	key As TKey,
	resultSelector As Func(Of TKey, TValue, TResult),
	defaultValueFactory As Func(Of TKey, TResult)
) As TResult
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetValueOrDefault : 
        dictionary : ConcurrentDictionary<'TKey, 'TValue> * 
        key : 'TKey * 
        resultSelector : Func<'TKey, 'TValue, 'TResult> * 
        defaultValueFactory : Func<'TKey, 'TResult> -> 'TResult 

```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">System.Collections.Concurrent.ConcurrentDictionary</a>(*TKey*, *TValue*)<br />The dictionary.</dd><dt>key</dt><dd>Type: *TKey*<br />The key.</dd><dt>resultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(*TKey*, *TValue*, *TResult*)<br />Function to select result.</dd><dt>defaultValueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TKey*, *TResult*)<br />Function to return default value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>The type of the key.</dd><dt>TValue</dt><dd>The type of the value.</dd><dt>TResult</dt><dd>Result type.</dd></dl>

#### Return Value
Type: *TResult*<br />Value, associated with the *key*, or value returned by *defaultValueFactory* if *key* does not exists in *dictionary*

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(*TKey*, *TValue*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_DictionaryExtensions">DictionaryExtensions Class</a><br /><a href="Overload_CodeJam_Collections_DictionaryExtensions_GetValueOrDefault">GetValueOrDefault Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />