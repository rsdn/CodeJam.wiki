# Range(*T*, *TKey*).Intersect Method (Range(*T*))
 

Returns an intersection of the the ranges.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public Range<T, TKey> Intersect(
	Range<T> other
)
```

**VB**<br />
``` VB
Public Function Intersect ( 
	other As Range(Of T)
) As Range(Of T, TKey)
```

**F#**<br />
``` F#
member Intersect : 
        other : Range<'T> -> Range<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>)<br />The range to intersect with.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">Range</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>, <a href="T_CodeJam_Ranges_Range_2">*TKey*</a>)<br />An intersection range or empty range if the ranges do not intersect.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_Range_2_Intersect">Intersect Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />