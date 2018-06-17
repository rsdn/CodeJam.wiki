# EnumerableExtensions.ToDictionary(*T*, *TKey*) Method (IEnumerable(*T*), Func(*T*, *TKey*), IEqualityComparer(*TKey*), DictionaryDuplicate)
 

Creates a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> according to a specified key selector function, a comparer and a duplicate handling policy.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static Dictionary<TKey, T> ToDictionary<T, TKey>(
	this IEnumerable<T> source,
	Func<T, TKey> keySelector,
	IEqualityComparer<TKey> comparer,
	DictionaryDuplicate duplicateHandling
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToDictionary(Of T, TKey) ( 
	source As IEnumerable(Of T),
	keySelector As Func(Of T, TKey),
	comparer As IEqualityComparer(Of TKey),
	duplicateHandling As DictionaryDuplicate
) As Dictionary(Of TKey, T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToDictionary : 
        source : IEnumerable<'T> * 
        keySelector : Func<'T, 'TKey> * 
        comparer : IEqualityComparer<'TKey> * 
        duplicateHandling : DictionaryDuplicate -> Dictionary<'TKey, 'T> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> to create a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> from.</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *TKey*)<br />A function to extract a key from each element.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> to compare keys.</dd><dt>duplicateHandling</dt><dd>Type: <a href="T_CodeJam_Collections_DictionaryDuplicate">CodeJam.Collections.DictionaryDuplicate</a><br />Policy for duplicate handling.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of *source*.</dd><dt>TKey</dt><dd>The type of the key returned by *keySelector*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(*TKey*, *T*)<br />A <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> that contains keys and values.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_ToDictionary">ToDictionary Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />