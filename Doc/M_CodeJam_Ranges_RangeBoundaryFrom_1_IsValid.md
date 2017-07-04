# RangeBoundaryFrom(*T*).IsValid Method 
 

Infrastructure helper method to check if the value can be used as the value of the boundary.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[EditorBrowsableAttribute(EditorBrowsableState.Never)]
public static bool IsValid(
	T value
)
```

**VB**<br />
``` VB
<EditorBrowsableAttribute(EditorBrowsableState.Never)>
Public Shared Function IsValid ( 
	value As T
) As Boolean
```

**F#**<br />
``` F#
[<EditorBrowsableAttribute(EditorBrowsableState.Never)>]
static member IsValid : 
        value : 'T -> bool 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">*T*</a><br />The value to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if it is safe to pass the value as a boundary constructor parameter.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom(T) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />