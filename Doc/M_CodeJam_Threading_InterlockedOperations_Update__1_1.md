# InterlockedOperations.Update(*T*) Method (*T*, *T*, Func(*T*, *T*, *T*))
 

Implements lock-free update pattern implementation based on compare-and-swap loop

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static T Update<T>(
	ref T value,
	T newValue,
	Func<T, T, T> updateCallback
)
where T : class

```

**VB**<br />
``` VB
Public Shared Function Update(Of T As Class) ( 
	ByRef value As T,
	newValue As T,
	updateCallback As Func(Of T, T, T)
) As T
```

**F#**<br />
``` F#
static member Update : 
        value : 'T byref * 
        newValue : 'T * 
        updateCallback : Func<'T, 'T, 'T> -> 'T  when 'T : not struct

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />Value to change.</dd><dt>newValue</dt><dd>Type: *T*<br />Precalculated new value.</dd><dt>updateCallback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(*T*, *T*, *T*)<br />Function to calculate new value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.Threading.InterlockedOperations.Update``1(``0@,``0,System.Func{``0,``0,``0})"\]</dd></dl>

#### Return Value
Type: *T*<br />New value.

## Remarks
Uses the same approach that used by c# compiler in event subscription methods

## See Also


#### Reference
<a href="T_CodeJam_Threading_InterlockedOperations">InterlockedOperations Class</a><br /><a href="Overload_CodeJam_Threading_InterlockedOperations_Update">Update Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />