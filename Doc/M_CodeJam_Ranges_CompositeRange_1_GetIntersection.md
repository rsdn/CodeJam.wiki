# CompositeRange(*T*).GetIntersection Method (Range(*T*))
 

Returns ranges that has intersections with passed range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public RangeIntersection<T> GetIntersection(
	Range<T> other
)
```

**VB**<br />
``` VB
Public Function GetIntersection ( 
	other As Range(Of T)
) As RangeIntersection(Of T)
```

**F#**<br />
``` F#
member GetIntersection : 
        other : Range<'T> -> RangeIntersection<'T> 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(<a href="T_CodeJam_Ranges_CompositeRange_1">*T*</a>)<br />The range to check.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeIntersection_1">RangeIntersection</a>(<a href="T_CodeJam_Ranges_CompositeRange_1">*T*</a>)<br />Ranges that has intersections with passed range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_1_GetIntersection">GetIntersection Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />