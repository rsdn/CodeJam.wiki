# RangeBoundaryFrom(*T*).WithValue Method (Func(*T*, *T*))
 

Creates a new boundary with updated value (if the current boundary has one). If the boundary has no value the method returns the boundary unchanged.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public RangeBoundaryFrom<T> WithValue(
	Func<T, T> newValueSelector
)
```

**VB**<br />
``` VB
Public Function WithValue ( 
	newValueSelector As Func(Of T, T)
) As RangeBoundaryFrom(Of T)
```

**F#**<br />
``` F#
member WithValue : 
        newValueSelector : Func<'T, 'T> -> RangeBoundaryFrom<'T> 

```


#### Parameters
&nbsp;<dl><dt>newValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">*T*</a>, <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">*T*</a>)<br />Callback to obtain a new value for the boundary. Used if the boundary has a value.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom</a>(<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">*T*</a>)<br />Range boundary with the same kind but with a new value (if the current boundary has one).

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_RangeBoundaryFrom_1_WithValue">WithValue Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />