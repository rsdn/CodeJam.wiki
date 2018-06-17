# Range(*T*, *TKey*).StartsAfter Method (RangeBoundaryFrom(*T*))
 

Determines whether the range starts after the boundary specified.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public bool StartsAfter(
	RangeBoundaryFrom<T> other
)
```

**VB**<br />
``` VB
Public Function StartsAfter ( 
	other As RangeBoundaryFrom(Of T)
) As Boolean
```

**F#**<br />
``` F#
member StartsAfter : 
        other : RangeBoundaryFrom<'T> -> bool 

```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>)<br />The boundary to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the range starts after the boundary.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_Range_2_StartsAfter">StartsAfter Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />