# CompositeRange(*T*, *TKey*).MakeExclusive Method 
 

Replaces inclusive boundaries with exclusive ones with the values from the selector callbacks

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T, TKey> MakeExclusive(
	Func<T, T> fromValueSelector,
	Func<T, T> toValueSelector
)
```

**VB**<br />
``` VB
Public Function MakeExclusive ( 
	fromValueSelector As Func(Of T, T),
	toValueSelector As Func(Of T, T)
) As CompositeRange(Of T, TKey)
```

**F#**<br />
``` F#
member MakeExclusive : 
        fromValueSelector : Func<'T, 'T> * 
        toValueSelector : Func<'T, 'T> -> CompositeRange<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>fromValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>)<br />Callback to obtain a new value for the From boundary. Used if the boundary is inclusive.</dd><dt>toValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>)<br />Callback to obtain a new value for the To boundary. Used if the boundary is inclusive.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />A range with exclusive boundaries.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />