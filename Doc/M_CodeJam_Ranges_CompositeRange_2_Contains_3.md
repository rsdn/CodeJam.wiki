# CompositeRange(*T*, *TKey*).Contains Method (RangeBoundaryTo(*T*))
 

Determines whether the composite range contains the specified range boundary.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public bool Contains(
	RangeBoundaryTo<T> other
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	other As RangeBoundaryTo(Of T)
) As Boolean
```

**F#**<br />
``` F#
member Contains : 
        other : RangeBoundaryTo<'T> -> bool 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">CodeJam.Ranges.RangeBoundaryTo</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>)<br />The boundary to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the composite range contains the boundary.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_Contains">Contains Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />