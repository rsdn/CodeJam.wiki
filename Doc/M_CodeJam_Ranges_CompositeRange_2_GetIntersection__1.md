# CompositeRange(*T*, *TKey*).GetIntersection(*TKey2*) Method (Range(*T*, *TKey2*))
 

Returns ranges that has intersections with passed range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public RangeIntersection<T, TKey> GetIntersection<TKey2>(
	Range<T, TKey2> other
)

```

**VB**<br />
``` VB
Public Function GetIntersection(Of TKey2) ( 
	other As Range(Of T, TKey2)
) As RangeIntersection(Of T, TKey)
```

**F#**<br />
``` F#
member GetIntersection : 
        other : Range<'T, 'TKey2> -> RangeIntersection<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, *TKey2*)<br />The range to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey2</dt><dd>The type of the other range key</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeIntersection_2">RangeIntersection</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />Ranges that has intersections with passed range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_GetIntersection">GetIntersection Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />