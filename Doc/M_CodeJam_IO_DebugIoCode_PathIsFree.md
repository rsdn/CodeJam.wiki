# DebugIoCode.PathIsFree Method 
 

Asserts that specified path is not a path to existent file or a directory.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void PathIsFree(
	string path
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub PathIsFree ( 
	path As String
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member PathIsFree : 
        path : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_IO_DebugIoCode">DebugIoCode Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />