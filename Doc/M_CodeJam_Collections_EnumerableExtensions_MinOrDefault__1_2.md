# EnumerableExtensions.MinOrDefault(*TSource*) Method (IEnumerable(*TSource*), IComparer(*TSource*), *TSource*)
 

Returns minimum item from the sequence or default value.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static TSource MinOrDefault<TSource>(
	this IEnumerable<TSource> source,
	IComparer<TSource> comparer,
	TSource defaultValue
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function MinOrDefault(Of TSource) ( 
	source As IEnumerable(Of TSource),
	comparer As IComparer(Of TSource),
	defaultValue As TSource
) As TSource
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member MinOrDefault : 
        source : IEnumerable<'TSource> * 
        comparer : IComparer<'TSource> * 
        defaultValue : 'TSource -> 'TSource 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />The sequence.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(*TSource*)<br />The comparer.</dd><dt>defaultValue</dt><dd>Type: *TSource*<br />The default value to return if the sequence.s empty.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The type of the elements in the source sequence.</dd></dl>

#### Return Value
Type: *TSource*<br />Minimum item from the sequence or default value

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_MinOrDefault">MinOrDefault Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />