# CompositeRange(*T*, *TKey*).TrimFrom Method (RangeBoundaryFrom(*T*))
 

Trims the range from the left.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T, TKey> TrimFrom(
	RangeBoundaryFrom<T> from
)
```

**VB**<br />
``` VB
Public Function TrimFrom ( 
	from As RangeBoundaryFrom(Of T)
) As CompositeRange(Of T, TKey)
```

**F#**<br />
``` F#
member TrimFrom : 
        from : RangeBoundaryFrom<'T> -> CompositeRange<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>)<br />A new boundary From.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />A range trimmed with a new From boundary.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_TrimFrom">TrimFrom Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />