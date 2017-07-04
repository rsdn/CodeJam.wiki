# PathHelpers.IsWellFormedContainerPath Method 
 

Checks if the path ends with directory or volume separator chars.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsWellFormedContainerPath(
	string path
)
```

**VB**<br />
``` VB
Public Shared Function IsWellFormedContainerPath ( 
	path As String
) As Boolean
```

**F#**<br />
``` F#
static member IsWellFormedContainerPath : 
        path : string -> bool 

```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the path ends with separator char; otherwise, `false`.

## See Also


#### Reference
<a href="T_CodeJam_IO_PathHelpers">PathHelpers Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />