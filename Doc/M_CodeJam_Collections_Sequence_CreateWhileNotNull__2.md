# Sequence.CreateWhileNotNull(*T*, *TResult*) Method (*T*, Func(*T*, *T*), Func(*T*, *TResult*))
 

Creates a sequence from start value and next element factory till factory returns null.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TResult> CreateWhileNotNull<T, TResult>(
	T start,
	Func<T, T> next,
	Func<T, TResult> resultSelector
)
where T : class

```

**VB**<br />
``` VB
Public Shared Function CreateWhileNotNull(Of T As Class, TResult) ( 
	start As T,
	next As Func(Of T, T),
	resultSelector As Func(Of T, TResult)
) As IEnumerable(Of TResult)
```

**F#**<br />
``` F#
static member CreateWhileNotNull : 
        start : 'T * 
        next : Func<'T, 'T> * 
        resultSelector : Func<'T, 'TResult> -> IEnumerable<'TResult>  when 'T : not struct

```


#### Parameters
&nbsp;<dl><dt>start</dt><dd>Type: *T*<br />Start value.</dd><dt>next</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *T*)<br />Next element factory.</dd><dt>resultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *TResult*)<br />A transform function to apply to each element.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of source element.</dd><dt>TResult</dt><dd>The type of result element</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)<br />Generated sequence.

## See Also


#### Reference
<a href="T_CodeJam_Collections_Sequence">Sequence Class</a><br /><a href="Overload_CodeJam_Collections_Sequence_CreateWhileNotNull">CreateWhileNotNull Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />