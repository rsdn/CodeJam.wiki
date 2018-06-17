# Range(*T*, *TKey*).TrimTo Method (RangeBoundaryTo(*T*))
 

Trims the range from the right.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public Range<T, TKey> TrimTo(
	RangeBoundaryTo<T> to
)
```

**VB**<br />
``` VB
Public Function TrimTo ( 
	to As RangeBoundaryTo(Of T)
) As Range(Of T, TKey)
```

**F#**<br />
``` F#
member TrimTo : 
        to : RangeBoundaryTo<'T> -> Range<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">CodeJam.Ranges.RangeBoundaryTo</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>)<br />A new boundary To.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">Range</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>, <a href="T_CodeJam_Ranges_Range_2">*TKey*</a>)<br />A range with a new To boundary or the source fange if the new boundary is greater than original or an empty range if the new To boundary is less than From boundary of the range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_Range_2_TrimTo">TrimTo Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />