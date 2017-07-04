# EnumerableExtensions.CombineWithPrevious(*T*, *TResult*) Method (IEnumerable(*T*), *T*, Func(*T*, *T*, *TResult*))
 

Combines item with previous value from the sequence.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TResult> CombineWithPrevious<T, TResult>(
	this IEnumerable<T> source,
	T seed,
	Func<T, T, TResult> prevNextSelector
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function CombineWithPrevious(Of T, TResult) ( 
	source As IEnumerable(Of T),
	seed As T,
	prevNextSelector As Func(Of T, T, TResult)
) As IEnumerable(Of TResult)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member CombineWithPrevious : 
        source : IEnumerable<'T> * 
        seed : 'T * 
        prevNextSelector : Func<'T, 'T, 'TResult> -> IEnumerable<'TResult> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The input sequence.</dd><dt>seed</dt><dd>Type: *T*<br />The seed value to be used as a previous for the first item in the sequence.</dd><dt>prevNextSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(*T*, *T*, *TResult*)<br />The previous next selector.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the item.</dd><dt>TResult</dt><dd>The type of the result.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)<br />Sequence of items combined with previous values from the sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_CombineWithPrevious">CombineWithPrevious Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />