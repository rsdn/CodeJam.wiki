# CompositeRange(*T*).Union Method (Range(*T*))
 

Returns a union range containing all subranges.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T> Union(
	Range<T> other
)
```

**VB**<br />
``` VB
Public Function Union ( 
	other As Range(Of T)
) As CompositeRange(Of T)
```

**F#**<br />
``` F#
member Union : 
        other : Range<'T> -> CompositeRange<'T> 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(<a href="T_CodeJam_Ranges_CompositeRange_1">*T*</a>)<br />The range to union with.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_1">*T*</a>)<br />A union range containing all subranges.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_1_Union">Union Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />