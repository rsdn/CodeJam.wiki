# CompositeRange(*T*, *TKey*).GetIntersection Method (*T*, *T*)
 

Returns ranges that has intersections with passed range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public RangeIntersection<T, TKey> GetIntersection(
	T from,
	T to
)
```

**VB**<br />
``` VB
Public Function GetIntersection ( 
	from As T,
	to As T
) As RangeIntersection(Of T, TKey)
```

**F#**<br />
``` F#
member GetIntersection : 
        from : 'T * 
        to : 'T -> RangeIntersection<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a><br />The boundary From value of the range to check.</dd><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a><br />The boundary To value of the range to check.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeIntersection_2">RangeIntersection</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />Ranges that has intersections with passed range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_GetIntersection">GetIntersection Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />