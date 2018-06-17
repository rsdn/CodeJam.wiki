# CompositeRange(*T*, *TKey*).Union Method (CompositeRange(*T*, *TKey*))
 

Returns a union range containing all subranges.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T, TKey> Union(
	CompositeRange<T, TKey> other
)
```

**VB**<br />
``` VB
Public Function Union ( 
	other As CompositeRange(Of T, TKey)
) As CompositeRange(Of T, TKey)
```

**F#**<br />
``` F#
member Union : 
        other : CompositeRange<'T, 'TKey> -> CompositeRange<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CodeJam.Ranges.CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />The range to union with.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />A union range containing all subranges.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_Union">Union Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />