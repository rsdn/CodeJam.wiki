# TempData.TempBase.DebugAssertValidPath Method 
 

Checks that the path is valid.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
protected static void DebugAssertValidPath(
	string path
)
```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
Protected Shared Sub DebugAssertValidPath ( 
	path As String
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
static member DebugAssertValidPath : 
        path : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_IO_TempData_TempBase">TempData.TempBase Class</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />