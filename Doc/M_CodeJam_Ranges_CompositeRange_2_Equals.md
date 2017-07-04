# CompositeRange(*T*, *TKey*).Equals Method (CompositeRange(*T*, *TKey*))
 

Indicates whether the current range is equal to another.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public bool Equals(
	CompositeRange<T, TKey> other
)
```

**VB**<br />
``` VB
Public Function Equals ( 
	other As CompositeRange(Of T, TKey)
) As Boolean
```

**F#**<br />
``` F#
abstract Equals : 
        other : CompositeRange<'T, 'TKey> -> bool 
override Equals : 
        other : CompositeRange<'T, 'TKey> -> bool 
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CodeJam.Ranges.CompositeRange</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />A range to compare with this.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`True` if the current range is equal to the *other* parameter; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_blank">IEquatable(T).Equals(T)</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_Equals">Equals Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />