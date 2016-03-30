# EnumerableExtensions.TopoSort(*T*, *TKey*) Method (IEnumerable(*T*), Func(*T*, IEnumerable(*T*)), Func(*T*, *TKey*), IEqualityComparer(*TKey*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Performs topological sort on *source*.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static List<T> TopoSort<T, TKey>(
	[NotNullAttribute] this IEnumerable<T> source,
	[NotNullAttribute][InstantHandleAttribute] Func<T, IEnumerable<T>> dependsOnGetter,
	[NotNullAttribute][InstantHandleAttribute] Func<T, TKey> keySelector,
	[NotNullAttribute] IEqualityComparer<TKey> keyComparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function TopoSort(Of T, TKey) ( 
	<NotNullAttribute> source As IEnumerable(Of T),
	<NotNullAttribute><InstantHandleAttribute> dependsOnGetter As Func(Of T, IEnumerable(Of T)),
	<NotNullAttribute><InstantHandleAttribute> keySelector As Func(Of T, TKey),
	<NotNullAttribute> keyComparer As IEqualityComparer(Of TKey)
) As List(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member TopoSort : 
        [<NotNullAttribute>] source : IEnumerable<'T> * 
        [<NotNullAttribute>][<InstantHandleAttribute>] dependsOnGetter : Func<'T, IEnumerable<'T>> * 
        [<NotNullAttribute>][<InstantHandleAttribute>] keySelector : Func<'T, 'TKey> * 
        [<NotNullAttribute>] keyComparer : IEqualityComparer<'TKey> -> List<'T> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />\[Missing <param name="source"/> documentation for "M:CodeJam.Collections.EnumerableExtensions.TopoSort``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.Collections.Generic.IEnumerable{``0}},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]</dd><dt>dependsOnGetter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*))<br />\[Missing <param name="dependsOnGetter"/> documentation for "M:CodeJam.Collections.EnumerableExtensions.TopoSort``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.Collections.Generic.IEnumerable{``0}},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *TKey*)<br />\[Missing <param name="keySelector"/> documentation for "M:CodeJam.Collections.EnumerableExtensions.TopoSort``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.Collections.Generic.IEnumerable{``0}},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]</dd><dt>keyComparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />\[Missing <param name="keyComparer"/> documentation for "M:CodeJam.Collections.EnumerableExtensions.TopoSort``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.Collections.Generic.IEnumerable{``0}},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /><dt>TKey</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(*T*)<br />\[Missing <returns> documentation for "M:CodeJam.Collections.EnumerableExtensions.TopoSort``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.Collections.Generic.IEnumerable{``0}},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_TopoSort">TopoSort Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />