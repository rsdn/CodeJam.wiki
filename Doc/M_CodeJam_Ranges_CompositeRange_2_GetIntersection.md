# CompositeRange(*T*, *TKey*).GetIntersection Method (Range(*T*))
 

Returns ranges that has intersections with passed range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public RangeIntersection<T, TKey> GetIntersection(
	Range<T> other
)
```

**VB**<br />
``` VB
Public Function GetIntersection ( 
	other As Range(Of T)
) As RangeIntersection(Of T, TKey)
```

**F#**<br />
``` F#
member GetIntersection : 
        other : Range<'T> -> RangeIntersection<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>)<br />The range to check.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeIntersection_2">RangeIntersection</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />Ranges that has intersections with passed range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_GetIntersection">GetIntersection Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />