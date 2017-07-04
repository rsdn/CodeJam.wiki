# DebugIoCode.IsWellFormedContainerPath Method 
 

Asserts that specified path is well formed and ends with directory or volume separator chars.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void IsWellFormedContainerPath(
	string path,
	string argName
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub IsWellFormedContainerPath ( 
	path As String,
	argName As String
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member IsWellFormedContainerPath : 
        path : string * 
        argName : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path.</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_IO_DebugIoCode">DebugIoCode Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />