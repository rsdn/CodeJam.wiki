# TempData.GetTempName Method (String)
 

Returns a random name for a temp file or directory.

**Namespace:**&nbsp;<a href="N_CodeJam_IO">CodeJam.IO</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static string GetTempName(
	string extension
)
```

**VB**<br />
``` VB
Public Shared Function GetTempName ( 
	extension As String
) As String
```

**F#**<br />
``` F#
static member GetTempName : 
        extension : string -> string 

```


#### Parameters
&nbsp;<dl><dt>extension</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The extension for thew filename.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A random name

## Remarks
The resulting name is a local name (does not include a base path)

## See Also


#### Reference
<a href="T_CodeJam_IO_TempData">TempData Class</a><br /><a href="Overload_CodeJam_IO_TempData_GetTempName">GetTempName Overload</a><br /><a href="N_CodeJam_IO">CodeJam.IO Namespace</a><br />