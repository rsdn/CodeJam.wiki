# Range.TryCreateExclusive(*T*) Method (*T*, *T*)
 

Tries to create the range. Returnss empty range if failed.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<T> TryCreateExclusive<T>(
	T fromValue,
	T toValue
)

```

**VB**<br />
``` VB
Public Shared Function TryCreateExclusive(Of T) ( 
	fromValue As T,
	toValue As T
) As Range(Of T)
```

**F#**<br />
``` F#
static member TryCreateExclusive : 
        fromValue : 'T * 
        toValue : 'T -> Range<'T> 

```


#### Parameters
&nbsp;<dl><dt>fromValue</dt><dd>Type: *T*<br />The value of the boundary From exclusive.</dd><dt>toValue</dt><dd>Type: *T*<br />The value of the boundary To exclusive.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_1">Range</a>(*T*)<br />A new range or empty range if the boundaries forms invalid range.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="Overload_CodeJam_Ranges_Range_TryCreateExclusive">TryCreateExclusive Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />