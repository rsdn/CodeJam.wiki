# Sequence.Create(*T*, *TResult*) Method (*T*, Func(*T*, Boolean), Func(*T*, *T*), Func(*T*, *TResult*))
 

Creates a sequence from start value and next element factory.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TResult> Create<T, TResult>(
	T start,
	Func<T, bool> predicate,
	Func<T, T> next,
	Func<T, TResult> resultSelector
)

```

**VB**<br />
``` VB
Public Shared Function Create(Of T, TResult) ( 
	start As T,
	predicate As Func(Of T, Boolean),
	next As Func(Of T, T),
	resultSelector As Func(Of T, TResult)
) As IEnumerable(Of TResult)
```

**F#**<br />
``` F#
static member Create : 
        start : 'T * 
        predicate : Func<'T, bool> * 
        next : Func<'T, 'T> * 
        resultSelector : Func<'T, 'TResult> -> IEnumerable<'TResult> 

```


#### Parameters
&nbsp;<dl><dt>start</dt><dd>Type: *T*<br />Start value.</dd><dt>predicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />A function to test each element for a condition.</dd><dt>next</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *T*)<br />Next element factory.</dd><dt>resultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *TResult*)<br />A transform function to apply to each element.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of source element.</dd><dt>TResult</dt><dd>The type of result element</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)<br />Generated sequence.

## See Also


#### Reference
<a href="T_CodeJam_Collections_Sequence">Sequence Class</a><br /><a href="Overload_CodeJam_Collections_Sequence_Create">Create Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />