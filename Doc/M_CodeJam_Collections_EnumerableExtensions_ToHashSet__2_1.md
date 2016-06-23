# EnumerableExtensions.ToHashSet(*T*, *TKey*) Method (IEnumerable(*T*), Func(*T*, *TKey*), IEqualityComparer(*TKey*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> with the specified equality comparer.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static HashSet<TKey> ToHashSet<T, TKey>(
	this IEnumerable<T> source,
	Func<T, TKey> keySelector,
	IEqualityComparer<TKey> comparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToHashSet(Of T, TKey) ( 
	source As IEnumerable(Of T),
	keySelector As Func(Of T, TKey),
	comparer As IEqualityComparer(Of TKey)
) As HashSet(Of TKey)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToHashSet : 
        source : IEnumerable<'T> * 
        keySelector : Func<'T, 'TKey> * 
        comparer : IEqualityComparer<'TKey> -> HashSet<'TKey> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> to create a <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> from.</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *TKey*)<br />A function to extract a key from each element.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />The <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> implementation to use to comparing values in the set, or `null` to use the default implementation for the set type.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of source.</dd><dt>TKey</dt><dd>The type of the key returned by *keySelector*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(*TKey*)<br />A <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet(T)</a> that contains keys from the input sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_ToHashSet">ToHashSet Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />