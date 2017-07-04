# EnumerableExtensions.GroupTopoSort(*T*) Method (ICollection(*T*), Func(*T*, IEnumerable(*T*)), IEqualityComparer(*T*))
 

Performs topological sort on *source*.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<T[]> GroupTopoSort<T>(
	this ICollection<T> source,
	Func<T, IEnumerable<T>> dependsOnGetter,
	IEqualityComparer<T> equalityComparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GroupTopoSort(Of T) ( 
	source As ICollection(Of T),
	dependsOnGetter As Func(Of T, IEnumerable(Of T)),
	equalityComparer As IEqualityComparer(Of T)
) As IEnumerable(Of T())
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GroupTopoSort : 
        source : ICollection<'T> * 
        dependsOnGetter : Func<'T, IEnumerable<'T>> * 
        equalityComparer : IEqualityComparer<'T> -> IEnumerable<'T[]> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">System.Collections.Generic.ICollection</a>(*T*)<br />Collection to sort.</dd><dt>dependsOnGetter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*))<br />Function that returns items dependent on specified item.</dd><dt>equalityComparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*T*)<br />Equality comparer for item comparison</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.Collections.EnumerableExtensions.GroupTopoSort``1(System.Collections.Generic.ICollection{``0},System.Func{``0,System.Collections.Generic.IEnumerable{``0}},System.Collections.Generic.IEqualityComparer{``0})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*[])<br />Topologically sorted list of items in *source*, separated by dependency level.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_GroupTopoSort">GroupTopoSort Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />