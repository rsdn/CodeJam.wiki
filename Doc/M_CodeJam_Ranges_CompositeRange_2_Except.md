# CompositeRange(*T*, *TKey*).Except Method (CompositeRange(*T*))
 

Returns source range with other range excluded.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T, TKey> Except(
	CompositeRange<T> other
)
```

**VB**<br />
``` VB
Public Function Except ( 
	other As CompositeRange(Of T)
) As CompositeRange(Of T, TKey)
```

**F#**<br />
``` F#
member Except : 
        other : CompositeRange<'T> -> CompositeRange<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CodeJam.Ranges.CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>)<br />The range to intersect with.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />Source range with other range excluded.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_Except">Except Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />