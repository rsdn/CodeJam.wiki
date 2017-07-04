# RangeBoundaryFrom(*T*) Constructor 
 

Creates a new range boundary.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public RangeBoundaryFrom(
	T value,
	RangeBoundaryFromKind boundaryKind
)
```

**VB**<br />
``` VB
Public Sub New ( 
	value As T,
	boundaryKind As RangeBoundaryFromKind
)
```

**F#**<br />
``` F#
new : 
        value : 'T * 
        boundaryKind : RangeBoundaryFromKind -> RangeBoundaryFrom
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">*T*</a><br />The value of the boundary. Infinite (or empty) boundaries should use default(T) or NegativeInfinity(T) (if the type has one) as the value.</dd><dt>boundaryKind</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFromKind">CodeJam.Ranges.RangeBoundaryFromKind</a><br />The kind of the boundary.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom(T) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />