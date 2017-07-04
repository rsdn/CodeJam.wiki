# Range(*T*).Equals Method (Range(*T*))
 

Indicates whether the current range is equal to another.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public bool Equals(
	Range<T> other
)
```

**VB**<br />
``` VB
Public Function Equals ( 
	other As Range(Of T)
) As Boolean
```

**F#**<br />
``` F#
abstract Equals : 
        other : Range<'T> -> bool 
override Equals : 
        other : Range<'T> -> bool 
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(<a href="T_CodeJam_Ranges_Range_1">*T*</a>)<br />A range to compare with this.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`True` if the current range is equal to the *other* parameter; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_blank">IEquatable(T).Equals(T)</a><br />

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_1">Range(T) Structure</a><br /><a href="Overload_CodeJam_Ranges_Range_1_Equals">Equals Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />