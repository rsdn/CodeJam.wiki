# Range.Create(*T*) Method (RangeBoundaryFrom(*T*), RangeBoundaryTo(*T*))
 

Creates the range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<T> Create<T>(
	RangeBoundaryFrom<T> from,
	RangeBoundaryTo<T> to
)

```

**VB**<br />
``` VB
Public Shared Function Create(Of T) ( 
	from As RangeBoundaryFrom(Of T),
	to As RangeBoundaryTo(Of T)
) As Range(Of T)
```

**F#**<br />
``` F#
static member Create : 
        from : RangeBoundaryFrom<'T> * 
        to : RangeBoundaryTo<'T> -> Range<'T> 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(*T*)<br />Boundary From.</dd><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">CodeJam.Ranges.RangeBoundaryTo</a>(*T*)<br />Boundary To.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_1">Range</a>(*T*)<br />A new range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="Overload_CodeJam_Ranges_Range_Create">Create Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />