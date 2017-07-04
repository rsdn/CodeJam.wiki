# Range.MaxTo(*T*) Method 
 

Returns the greater one of the two To boundaries.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static RangeBoundaryTo<T> MaxTo<T>(
	T value1,
	T value2
)

```

**VB**<br />
``` VB
Public Shared Function MaxTo(Of T) ( 
	value1 As T,
	value2 As T
) As RangeBoundaryTo(Of T)
```

**F#**<br />
``` F#
static member MaxTo : 
        value1 : 'T * 
        value2 : 'T -> RangeBoundaryTo<'T> 

```


#### Parameters
&nbsp;<dl><dt>value1</dt><dd>Type: *T*<br />The value of the boundary1.</dd><dt>value2</dt><dd>Type: *T*<br />The value of the boundary2.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the boundary value.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeBoundaryTo_1">RangeBoundaryTo</a>(*T*)<br />The greater one of the two To boundaries.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />