# EnumerableExtensions.MinOrDefault(*TSource*, *T*) Method (IEnumerable(*TSource*), Func(*TSource*, *T*), IComparer(*T*), *T*)
 

Returns minimum item from the sequence or default value.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static T MinOrDefault<TSource, T>(
	this IEnumerable<TSource> source,
	Func<TSource, T> selector,
	IComparer<T> comparer,
	T defaultValue
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function MinOrDefault(Of TSource, T) ( 
	source As IEnumerable(Of TSource),
	selector As Func(Of TSource, T),
	comparer As IComparer(Of T),
	defaultValue As T
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member MinOrDefault : 
        source : IEnumerable<'TSource> * 
        selector : Func<'TSource, 'T> * 
        comparer : IComparer<'T> * 
        defaultValue : 'T -> 'T 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />The sequence.</dd><dt>selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *T*)<br />The value selector.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(*T*)<br />The comparer.</dd><dt>defaultValue</dt><dd>Type: *T*<br />The default value to return if the sequence.s empty.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The type of the elements in the source sequence.</dd><dt>T</dt><dd>Type of the value.</dd></dl>

#### Return Value
Type: *T*<br />Minimum item from the sequence or default value

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_MinOrDefault">MinOrDefault Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />