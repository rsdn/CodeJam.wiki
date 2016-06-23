# EnumerableExtensions.AggregateOrDefault(*TSource*) Method (IEnumerable(*TSource*), Func(*TSource*, *TSource*, *TSource*), Func(*TSource*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Applies an accumulator function over a sequence.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TSource AggregateOrDefault<TSource>(
	this IEnumerable<TSource> source,
	Func<TSource, TSource, TSource> func,
	Func<TSource> defaultSelector
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AggregateOrDefault(Of TSource) ( 
	source As IEnumerable(Of TSource),
	func As Func(Of TSource, TSource, TSource),
	defaultSelector As Func(Of TSource)
) As TSource
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member AggregateOrDefault : 
        source : IEnumerable<'TSource> * 
        func : Func<'TSource, 'TSource, 'TSource> * 
        defaultSelector : Func<'TSource> -> 'TSource 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> to aggregate over.</dd><dt>func</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(*TSource*, *TSource*, *TSource*)<br />An accumulator function to be invoked on each element.</dd><dt>defaultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*TSource*)<br />A function to select default value if the source is empty.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The type of the elements of source.</dd></dl>

#### Return Value
Type: *TSource*<br />The final accumulator value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_AggregateOrDefault">AggregateOrDefault Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />