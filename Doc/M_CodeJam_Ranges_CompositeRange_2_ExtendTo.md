# CompositeRange(*T*, *TKey*).ExtendTo Method (RangeBoundaryTo(*T*))
 

Extends the range from the right.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T, TKey> ExtendTo(
	RangeBoundaryTo<T> to
)
```

**VB**<br />
``` VB
Public Function ExtendTo ( 
	to As RangeBoundaryTo(Of T)
) As CompositeRange(Of T, TKey)
```

**F#**<br />
``` F#
member ExtendTo : 
        to : RangeBoundaryTo<'T> -> CompositeRange<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">CodeJam.Ranges.RangeBoundaryTo</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>)<br />A new boundary To.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />A range with a new To boundary or the source fange if the new boundary is less than original.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_ExtendTo">ExtendTo Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />