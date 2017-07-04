# CompositeRange(*T*, *TKey*).ContainingRange Property 
 

Range that contains all subranges.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public Range<T> ContainingRange { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ContainingRange As Range(Of T)
	Get
```

**F#**<br />
``` F#
abstract ContainingRange : Range<'T> with get
override ContainingRange : Range<'T> with get
```


#### Property Value
Type: <a href="T_CodeJam_Ranges_Range_1">Range</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>)<br />The containing range.

#### Implements
<a href="P_CodeJam_Ranges_ICompositeRange_1_ContainingRange">ICompositeRange(T).ContainingRange</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />