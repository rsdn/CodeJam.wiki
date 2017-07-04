# HashCode.CombineValues(*T*) Method (IEnumerable(*T*))
 

Combines hash codes.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static int CombineValues<T>(
	IEnumerable<T> values
)

```

**VB**<br />
``` VB
Public Shared Function CombineValues(Of T) ( 
	values As IEnumerable(Of T)
) As Integer
```

**F#**<br />
``` F#
static member CombineValues : 
        values : IEnumerable<'T> -> int 

```


#### Parameters
&nbsp;<dl><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The sequence to combine hash codes.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.HashCode.CombineValues``1(System.Collections.Generic.IEnumerable{``0})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Combined hash code.

## See Also


#### Reference
<a href="T_CodeJam_HashCode">HashCode Class</a><br /><a href="Overload_CodeJam_HashCode_CombineValues">CombineValues Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />