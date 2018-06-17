# CompositeRange(*T*, *TKey*).ExtendTo Method (*T*)
 

Extends the range from the right.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T, TKey> ExtendTo(
	T to
)
```

**VB**<br />
``` VB
Public Function ExtendTo ( 
	to As T
) As CompositeRange(Of T, TKey)
```

**F#**<br />
``` F#
member ExtendTo : 
        to : 'T -> CompositeRange<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a><br />A new value To.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />A range with a new To boundary or the source fange if the new boundary is less than original.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_ExtendTo">ExtendTo Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />