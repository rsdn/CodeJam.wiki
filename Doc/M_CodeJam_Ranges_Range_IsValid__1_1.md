# Range.IsValid(*T*) Method (*T*, *T*)
 

Returns true if the boundaries can be used for valid range creation.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsValid<T>(
	T from,
	T to
)

```

**VB**<br />
``` VB
Public Shared Function IsValid(Of T) ( 
	from As T,
	to As T
) As Boolean
```

**F#**<br />
``` F#
static member IsValid : 
        from : 'T * 
        to : 'T -> bool 

```


#### Parameters
&nbsp;<dl><dt>from</dt><dd>Type: *T*<br />The value of the boundary From.</dd><dt>to</dt><dd>Type: *T*<br />The value of the boundary To.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the boundaries can be used for valid range creation.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range">Range Class</a><br /><a href="Overload_CodeJam_Ranges_Range_IsValid">IsValid Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />