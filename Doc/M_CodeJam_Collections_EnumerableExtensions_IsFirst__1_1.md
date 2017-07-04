# EnumerableExtensions.IsFirst(*TSource*) Method (IEnumerable(*TSource*), *TSource*, IEqualityComparer(*TSource*))
 

Checks, if *item* is first element of *source*.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsFirst<TSource>(
	this IEnumerable<TSource> source,
	TSource item,
	IEqualityComparer<TSource> comparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsFirst(Of TSource) ( 
	source As IEnumerable(Of TSource),
	item As TSource,
	comparer As IEqualityComparer(Of TSource)
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member IsFirst : 
        source : IEnumerable<'TSource> * 
        item : 'TSource * 
        comparer : IEqualityComparer<'TSource> -> bool 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> to check.</dd><dt>item</dt><dd>Type: *TSource*<br />Source item to compare with first element.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TSource*)<br />The comparer.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The type of the elements of source.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if *source* has at least one element and first element is equals to *item*, otherwise `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_IsFirst">IsFirst Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />