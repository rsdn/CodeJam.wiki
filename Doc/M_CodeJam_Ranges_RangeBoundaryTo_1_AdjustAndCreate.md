# RangeBoundaryTo(*T*).AdjustAndCreate Method 
 

Infrastructure helper method to create a boundary that handles default and infinite values. The boundaryKind should be either Inclusive or Exclusive

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static RangeBoundaryTo<T> AdjustAndCreate(
	T value,
	RangeBoundaryToKind boundaryKind
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function AdjustAndCreate ( 
	value As T,
	boundaryKind As RangeBoundaryToKind
) As RangeBoundaryTo(Of T)
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member AdjustAndCreate : 
        value : 'T * 
        boundaryKind : RangeBoundaryToKind -> RangeBoundaryTo<'T> 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">*T*</a><br />The value of the boundary.</dd><dt>boundaryKind</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryToKind">CodeJam.Ranges.RangeBoundaryToKind</a><br />The kind of the boundary.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">RangeBoundaryTo</a>(<a href="T_CodeJam_Ranges_RangeBoundaryTo_1">*T*</a>)<br />A new range boundary.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeBoundaryTo_1">RangeBoundaryTo(T) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />