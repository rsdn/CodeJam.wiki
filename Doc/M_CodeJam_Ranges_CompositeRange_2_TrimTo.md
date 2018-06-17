# CompositeRange(*T*, *TKey*).TrimTo Method (RangeBoundaryTo(*T*))
 

Trims the range from the right.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T, TKey> TrimTo(
	RangeBoundaryTo<T> to
)
```

**VB**<br />
``` VB
Public Function TrimTo ( 
	to As RangeBoundaryTo(Of T)
) As CompositeRange(Of T, TKey)
```

**F#**<br />
``` F#
member TrimTo : 
        to : RangeBoundaryTo<'T> -> CompositeRange<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">CodeJam.Ranges.RangeBoundaryTo</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>)<br />A new boundary To.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />A range trimmed with a new To boundary.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_TrimTo">TrimTo Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />