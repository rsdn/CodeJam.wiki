# Range.Max(*T*) Method (RangeBoundaryFrom(*T*), RangeBoundaryFrom(*T*))
 

Returns the greater one of the two boundaries.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static RangeBoundaryFrom<T> Max<T>(
	RangeBoundaryFrom<T> boundary1,
	RangeBoundaryFrom<T> boundary2
)

```

**VB**<br />
``` VB
Public Shared Function Max(Of T) ( 
	boundary1 As RangeBoundaryFrom(Of T),
	boundary2 As RangeBoundaryFrom(Of T)
) As RangeBoundaryFrom(Of T)
```

**F#**<br />
``` F#
static member Max : 
        boundary1 : RangeBoundaryFrom<'T> * 
        boundary2 : RangeBoundaryFrom<'T> -> RangeBoundaryFrom<'T> 

```


#### Parameters
&nbsp;<dl><dt>boundary1</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(*T*)<br />The boundary1.</dd><dt>boundary2</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(*T*)<br />The boundary2.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the boundary value.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom</a>(*T*)<br />The greater one of the two boundaries.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="Overload_CodeJam_Ranges_Range_Max">Max Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />