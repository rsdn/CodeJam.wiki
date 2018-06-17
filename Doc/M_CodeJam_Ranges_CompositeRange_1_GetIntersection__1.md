# CompositeRange(*T*).GetIntersection(*TKey2*) Method (Range(*T*, *TKey2*))
 

Returns ranges that has intersections with passed range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public RangeIntersection<T> GetIntersection<TKey2>(
	Range<T, TKey2> other
)

```

**VB**<br />
``` VB
Public Function GetIntersection(Of TKey2) ( 
	other As Range(Of T, TKey2)
) As RangeIntersection(Of T)
```

**F#**<br />
``` F#
member GetIntersection : 
        other : Range<'T, 'TKey2> -> RangeIntersection<'T> 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(<a href="T_CodeJam_Ranges_CompositeRange_1">*T*</a>, *TKey2*)<br />The range to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey2</dt><dd>The type of the other range key</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeIntersection_1">RangeIntersection</a>(<a href="T_CodeJam_Ranges_CompositeRange_1">*T*</a>)<br />Ranges that has intersections with passed range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_1_GetIntersection">GetIntersection Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />