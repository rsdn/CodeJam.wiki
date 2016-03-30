# EnumerableExtensions.DistinctBy(*TSource*, *TKey*) Method (IEnumerable(*TSource*), Func(*TSource*, *TKey*), IEqualityComparer(*TKey*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a sequence with distinct elements from the input sequence based on the specified key and key comparer.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static IEnumerable<TSource> DistinctBy<TSource, TKey>(
	[NotNullAttribute] this IEnumerable<TSource> source,
	[NotNullAttribute] Func<TSource, TKey> keySelector,
	IEqualityComparer<TKey> comparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function DistinctBy(Of TSource, TKey) ( 
	<NotNullAttribute> source As IEnumerable(Of TSource),
	<NotNullAttribute> keySelector As Func(Of TSource, TKey),
	comparer As IEqualityComparer(Of TKey)
) As IEnumerable(Of TSource)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member DistinctBy : 
        [<NotNullAttribute>] source : IEnumerable<'TSource> * 
        [<NotNullAttribute>] keySelector : Func<'TSource, 'TKey> * 
        comparer : IEqualityComparer<'TKey> -> IEnumerable<'TSource> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />The sequence to return distinct elements from.</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *TKey*)<br />A function to extract the key for each element.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> to compare values.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd /><dt>TKey</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> that contains distinct elements from the source sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_DistinctBy">DistinctBy Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />