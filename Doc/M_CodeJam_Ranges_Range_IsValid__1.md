# Range.IsValid(*T*) Method (RangeBoundaryFrom(*T*), RangeBoundaryTo(*T*))
 

Returns true if the boundaries can be used for valid range creation.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsValid<T>(
	RangeBoundaryFrom<T> from,
	RangeBoundaryTo<T> to
)

```

**VB**<br />
``` VB
Public Shared Function IsValid(Of T) ( 
	from As RangeBoundaryFrom(Of T),
	to As RangeBoundaryTo(Of T)
) As Boolean
```

**F#**<br />
``` F#
static member IsValid : 
        from : RangeBoundaryFrom<'T> * 
        to : RangeBoundaryTo<'T> -> bool 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(*T*)<br />Boundary From.</dd><dt>to</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">CodeJam.Ranges.RangeBoundaryTo</a>(*T*)<br />Boundary To.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the boundaries can be used for valid range creation.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="Overload_CodeJam_Ranges_Range_IsValid">IsValid Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />