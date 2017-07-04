# RangeBoundaryFrom(*T*).WithValue(*T2*) Method (Func(*T*, *T2*))
 

Creates a new boundary with updated value (if the current boundary has one). If the boundary has no value the method returns the boundary unchanged.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public RangeBoundaryFrom<T2> WithValue<T2>(
	Func<T, T2> newValueSelector
)

```

**VB**<br />
``` VB
Public Function WithValue(Of T2) ( 
	newValueSelector As Func(Of T, T2)
) As RangeBoundaryFrom(Of T2)
```

**F#**<br />
``` F#
member WithValue : 
        newValueSelector : Func<'T, 'T2> -> RangeBoundaryFrom<'T2> 

```


#### Parameters
&nbsp;<dl><dt>newValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">*T*</a>, *T2*)<br />Callback to obtain a new value for the boundary. Used if the boundary has a value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T2</dt><dd>The new type of the range value</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom</a>(*T2*)<br />Range boundary with the same kind but with a new value (if the current boundary has one).

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_RangeBoundaryFrom_1_WithValue">WithValue Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />