# Range.Min(*T*) Method (RangeBoundaryTo(*T*), RangeBoundaryTo(*T*))
 

Returns the less one of the two boundaries.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static RangeBoundaryTo<T> Min<T>(
	RangeBoundaryTo<T> boundary1,
	RangeBoundaryTo<T> boundary2
)

```

**VB**<br />
``` VB
Public Shared Function Min(Of T) ( 
	boundary1 As RangeBoundaryTo(Of T),
	boundary2 As RangeBoundaryTo(Of T)
) As RangeBoundaryTo(Of T)
```

**F#**<br />
``` F#
static member Min : 
        boundary1 : RangeBoundaryTo<'T> * 
        boundary2 : RangeBoundaryTo<'T> -> RangeBoundaryTo<'T> 

```


#### Parameters
&nbsp;<dl><dt>boundary1</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">CodeJam.Ranges.RangeBoundaryTo</a>(*T*)<br />The boundary1.</dd><dt>boundary2</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">CodeJam.Ranges.RangeBoundaryTo</a>(*T*)<br />The boundary2.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the boundary value.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">RangeBoundaryTo</a>(*T*)<br />The less one of the two boundaries.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="Overload_CodeJam_Ranges_Range_Min">Min Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />