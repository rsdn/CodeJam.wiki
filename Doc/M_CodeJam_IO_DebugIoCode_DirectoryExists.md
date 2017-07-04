# DebugIoCode.DirectoryExists Method 
 

Asserts that specified directory does exist.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
public static void DirectoryExists(
	string directoryPath,
	string argName
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Public Shared Sub DirectoryExists ( 
	directoryPath As String,
	argName As String
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member DirectoryExists : 
        directoryPath : string * 
        argName : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>directoryPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Path to the directory.</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_IO_DebugIoCode">DebugIoCode Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />