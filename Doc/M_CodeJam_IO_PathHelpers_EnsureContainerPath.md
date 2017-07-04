# PathHelpers.EnsureContainerPath Method 
 

Appends directory separator char if the path is not a volume or directory path.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static string EnsureContainerPath(
	string path
)
```

**VB**<br />
``` VB
Public Shared Function EnsureContainerPath ( 
	path As String
) As String
```

**F#**<br />
``` F#
static member EnsureContainerPath : 
        path : string -> string 

```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Path that ends with one of path separator chars.

## See Also


#### Reference
<a href="T_CodeJam_IO_PathHelpers">PathHelpers Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />