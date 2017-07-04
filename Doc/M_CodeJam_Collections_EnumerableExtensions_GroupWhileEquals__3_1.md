# EnumerableExtensions.GroupWhileEquals(*T*, *TItem*, *TKey*) Method (IEnumerable(*T*), Func(*T*, *TKey*), Func(*T*, *TItem*), IEqualityComparer(*TKey*))
 

Groups items in the sequence while they have same grouping key.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<IGrouping<TKey, TItem>> GroupWhileEquals<T, TItem, TKey>(
	this IEnumerable<T> source,
	Func<T, TKey> keySelector,
	Func<T, TItem> itemSelector,
	IEqualityComparer<TKey> comparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GroupWhileEquals(Of T, TItem, TKey) ( 
	source As IEnumerable(Of T),
	keySelector As Func(Of T, TKey),
	itemSelector As Func(Of T, TItem),
	comparer As IEqualityComparer(Of TKey)
) As IEnumerable(Of IGrouping(Of TKey, TItem))
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GroupWhileEquals : 
        source : IEnumerable<'T> * 
        keySelector : Func<'T, 'TKey> * 
        itemSelector : Func<'T, 'TItem> * 
        comparer : IEqualityComparer<'TKey> -> IEnumerable<IGrouping<'TKey, 'TItem>> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The source.</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *TKey*)<br />The grouping key selector.</dd><dt>itemSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *TItem*)<br />The item selector.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />The comparer.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of items in sequence</dd><dt>TItem</dt><dd>The type of resulting item.</dd><dt>TKey</dt><dd>The type of the grouping key.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb344977" target="_blank">IGrouping</a>(*TKey*, *TItem*))<br />Grouped items with grouping key.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_GroupWhileEquals">GroupWhileEquals Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />